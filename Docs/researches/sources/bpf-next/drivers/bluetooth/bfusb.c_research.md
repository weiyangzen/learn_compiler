# Research: sources/bpf-next/drivers/bluetooth/bfusb.c

Source group: `group-001071-e77b85f73b7f`
Grouped report: `Docs/researches/groups/group-001071-e77b85f73b7f_research.md`

## `sources/bpf-next/drivers/bluetooth/bfusb.c`
- Purpose: AVM BlueFRITZ! USB HCI transport driver, including initial firmware load and a custom block-framed bulk transport.
- Important symbols/configuration: `struct bfusb_data` owns queues, locks, URB recycling, pending/completed transmit tracking, and packet reassembly state; `bfusb_load_firmware` switches USB configurations to bootstrap the device using `bfubase.frm`; `bfusb_send_frame` packetizes HCI frames into BFUSB blocks with 3-byte headers; `bfusb_recv_block` and `bfusb_rx_complete` reconstruct HCI event/ACL/SCO packets.
- Dependencies: USB bulk/control URBs, firmware loader, sk_buff queues, Bluetooth HCI core, and device-specific framing rules (`BFUSB_MAX_BLOCK_SIZE`, block header flags).
- Integration role: unlike `ath3k`/`bcm203x`, this is a full HCI transport registering an `hci_dev`; after firmware load it handles runtime TX/RX over USB bulk endpoints.
- Risks: TX/RX paths use read/write locks and multiple skb queues; framing bugs can corrupt reassembly; firmware load manipulates `udev->toggle[]` and USB configurations directly; error handling often falls back to `-EIO`, obscuring root cause.
- Study notes: separate the driver into two phases: pre-HCI firmware bootstrap, then steady-state framed HCI transport with URB recycling.
