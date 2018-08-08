Local Windows Hot wallet - VPS Ubuntu 16.04 Cold wallet setup
-------------------------------------------------------------------------------------------

We will be setting up two wallets:

1- One wallet is installed remotely on the VPS, it will not have funds in it, so it considered cold.
2- One wallet is installed locally on your Windows system, it will have the funds in it, so it is considered hot. This acts as a proof that you own the funds, and as a remote control.

After the install, you can shut down your local wallet anytime, and the remote wallet will continue working 24/7, and it will be sending your rewards to your local wallet.

For this to work, you will need to rent a VPS, like at arubacloud.com, interserver.net, scaleway.com, vultur.com

-----------------------
The Local wallet Setup:
-----------------------

First download Vortex wallet and let it sync.

Open yourself a new notepad textfile to paste all your informations for future use.

What you are searching for is these informations:

Masternode deposit address:
Masternode private key:
Remote IP address and port:
Valid Masternode Transaction Hash:
Valid Masternode Transaction Index:

To find those infos, 
Go to Help -> Debug Window and select Console tab

In the Console window bottom field, type "getaccountaddress MN" and copy the result to your notepad.
This is your MASTERNODE DEPOSIT ADDRESS, where you will deposit the coins to create a masternode. Pay exact amount of coins to this address. No more, no less.
You need 15 confirmations on your valid tx to start your masternode.

In the Console Debug window enter “masternode genkey” and copy the result to your notepad.
This is your MASTERNODE PRIVKEY. 

Now we need to find the Valid transaction proof:  

Go to the help, debug window, console.

Type "masternode outputs"

You will get only empty {} if your transaction did not work properly or input is locked.
If you have a valid transaction you will get something like this:

{
    "9876235987jkghfkjashogfre987634259876342oiuyfihg98762135" : "0"
}

This is your "VALID TRANSACTION HASH" followed by your "TRANSACTION INDEX"

Copy-paste the long string in your notepad (without all the extra caracters {  : ")    that is your Tx Hash.
Then copy-paste to your notepad the alone number (0 or 1), that is called the Index.


We are now ready to create the masternode:

Go to the local wallet, masternode tab, click create.

Fill in the fields:

Alias: 		(random name of your masternode)
Address:	(IP:Port  example 23.34.32.220:30000)  IP is your remote VPS IP Address, Default Port for Vortex is 30000
PrivKey:	Your masternode private key
TxHash:	Your valid Transaction hash, (the long string clean without the extra stuff)
Output Index:	Your valid transaction index (0 or 1)
Reward Address:	 Leave blank
Reward:	Leave blank

click ok,

Close the wallet by going to File -> Exit.

It should have created a file in your %appdata/Vortex folder called masternode.conf

You can open it to check (Optional)

In there you should have just one long string with all your infos one after the others:

	Alias Address:Port PrivKey TxHash Index 

Now you know where to find it.

Open wallet again.

The Local side is done, now we need to setup the VPS:


------------------------------------------------
Setting up the remote wallet on VPS 
------------------------------------------------

We will be copy-pasting commands one by one in the VPS console:

(in Ubuntu console you paste using right click-enter. Ctrl-C and Ctrl-V doesn't work. Selection automatically copies to clipboard also).



sudo apt-get update && sudo apt-get install unzip libboost-system-dev libboost-filesystem-dev libboost-program-options-dev libboost-thread-dev libdb-dev libdb++-dev  -y 

sudo add-apt-repository ppa:bitcoin/bitcoin -y && sudo apt-get update

sudo apt-get install libdb4.8-dev libdb4.8++-dev libminiupnpc-dev libevent-pthreads-2.0-5 -y && wget https://github.com/supervortex/vortex/releases/download/1.0.0.0/Ubuntu16.04.zip && unzip Ubuntu16.04.zip  && sudo chmod +x Vortexd

./Vortexd

nano ~/.Vortex/Vortex.conf


##navigate and edit the file to make it look like this:
##(Change username and password)

`rpcuser=(yourrandomuser)`

`rpcpassword=(yourrandompassword)`

`rpcallowip=127.0.0.1`

`listen=1`

`server=1`

`daemon=1`

`logintimestamps=1`

`maxconnections=256`

`masternode=1`

`masternodeprivkey=(from local wallet)`

##(Save And Exit)

./Vortexd

You should see server starting, and let it sync for a while.
To check the status of your masternode, press enter (or ctrl+c) to get command line active if it's not and type:

./Vortexd getinfo 

./Vortexd masternode status


Once the blocks number is the same that you can see in the help-debug window-information of your synced local wallet, or on the block explorer, it means your vps wallet is synced.

Restart your local wallet,  go to Masternodes -> My Masternodes. Press Update.

If you did the procedure to setup your local wallet, you should see your masternode so UNLOCK wallet if it is locked and press Start all and then Update again.

You should see "Masternode is Running."

You don't need to keep you local open now. 

Your VPS "masternode status" command should show when it works fine.
    "status" : 9,
    "pubKeyMasternode" : "yourpubkey",

DO NOT hit "Start" or "Start all" everytime when you open your local to check of working masternode. Press "Update", wait for list of all masternode to refresh and then pres "Update" again.

