# Research: sources/bpf-next/drivers/net/wan/hdlc_raw_eth.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/hdlc_raw_eth.c`
- Purpose: Ethernet emulation over raw HDLC.
- Important symbols/config: `eth_tx()` pads frames to `ETH_ZLEN`; protocol ops use `eth_type_trans` for RX and a custom TX wrapper; `raw_eth_ioctl()` re-runs `ether_setup(dev)` while preserving `tx_queue_len`.
- Dependencies: generic HDLC core plus Ethernet helpers.
- Integration role: repurposes an HDLC device into an Ethernet-like netdevice, randomizes MAC with `eth_hw_addr_random()`, clears `IFF_TX_SKB_SHARING`, and leaves framing to the hardware/raw HDLC path.
- Risks/study notes: `ether_setup()` rewrites many netdevice fields, so this file relies on core comments in `hdlc.c` about later reinitialization. There is no explicit encapsulation header here; Ethernet payloads ride directly over the underlying HDLC framing.
