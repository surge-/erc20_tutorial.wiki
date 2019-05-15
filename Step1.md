1. Install all needed staff 
https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Ubuntu

2.

`pragma solidity >=0.4.0 <0.7.0;`

`contract SimpleStorage {`
    `uint256 storedData;`

    `function set(uint256 x) public {`
        `storedData = x;`
    `}`

    `function get() public view returns (uint256) {`
        `return storedData;`
    `}`
`}`


`geth --dev --datadir mychain/data/  console`

`geth attach /home/surge/Workspace/_studio/web3/mychain/data/geth.ipc`

`echo "var greeterOutput=`solc --optimize --combined-json abi,bin,interface greeter.sol`" > greeter.js`

`echo "var storageOutput=`solc --optimize --combined-json abi,bin,interface Storage.sol`" > storage.js`

`contract_abi = greeterOutput.contracts['greeter.sol:SimpleStorage'].abi`

`contrac_bin = "0x"+greeterOutput.contracts['greeter.sol:SimpleStorage'].bin`


`greeter_contract = eth.contract(JSON.parse(contract_abi))`

`miner.start(1)`

`personal.unlockAccount(eth.accounts[0], "", 300000)`

`deployTransationObject = { from: eth.accounts[0], data: contrac_bin, gas: 2000000 }`

`greeter_instance = greeter_contract.new(deployTransationObject)`

`eth.getTransactionReceipt("0xbaa42b92ed0751fbf168efc2a51f26c0d473dd81c76185b888cb1be643acd989")`


`greeter = greeter_contract.at("0x549b1638588890660051570e8ad3a411be3a9850")`

`greeter.get()`

`greeter.set.sendTransaction(123, {from: eth.accounts[0], gas: 1000000})`