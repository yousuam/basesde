# basesdeimport time
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

# Put the wallet you want to track
WATCH_WALLET = Web3.to_checksum_address("0xYOUR_WALLET_HERE")

CHECK_INTERVAL = 10  # seconds


def main():
    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect to Base RPC")

    print("Connected to Base")
    print("Watching wallet:", WATCH_WALLET)

    last_balance = None

    while True:
        try:
            balance = w3.eth.get_balance(WATCH_WALLET)
            balance_eth = w3.from_wei(balance, "ether")

            if last_balance is None:
                print("Initial balance:", balance_eth)
                last_balance = balance
            else:
                if balance != last_balance:
                    diff = balance - last_balance
                    diff_eth = w3.from_wei(diff, "ether")

                    print("\n💰 Balance Change Detected")
                    print("New balance:", balance_eth)
                    print("Change:", diff_eth)

                    last_balance = balance

            time.sleep(CHECK_INTERVAL)

        except Exception as e:
            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
