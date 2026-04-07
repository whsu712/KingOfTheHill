# KingOfTheHill
BaseKingOfTheHill.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.34;

contract BaseKingOfTheHill {
    address public currentKing;
    uint256 public currentPrice;
    uint256 public treasuryBalance;

    event NewKing(
        address indexed oldKing,
        address indexed newKing,
        uint256 newPrice,
        uint256 timestamp
    );

    constructor() {
        owner = msg.sender;
    }

    address public immutable owner;

    modifier onlyOwner() {
        require(msg.sender == owner, "Only owner can call this");
        _;
    }

    function becomeKing() external payable {
        require(msg.value > currentPrice + 0.001 ether, "Must pay more than current king + 0.001 ETH");

        uint256 oldPrice = currentPrice;
        address oldKing = currentKing;

        // give last King 10% lotter
        if (oldKing != address(0)) {
            uint256 reward = msg.value * 10 / 100;
            payable(oldKing).transfer(reward);
            treasuryBalance += msg.value - reward;
        } else {
            treasuryBalance += msg.value;
        }

        currentKing = msg.sender;
        currentPrice = msg.value;

        emit NewKing(oldKing, msg.sender, msg.value, block.timestamp);
    }

    function claimTreasury() external onlyOwner {
        uint256 amount = treasuryBalance;
        treasuryBalance = 0;
        payable(owner).transfer(amount);
    }

    function getCurrentKing() external view returns (address, uint256) {
        return (currentKing, currentPrice);
    }

    function getContractInfo() external pure returns (string memory) {
        return "BaseKingOfTheHill - Become the King by paying more than the current King!";
    }
}

# KingOfTheHill
BaseKingOfTheHill.sol
