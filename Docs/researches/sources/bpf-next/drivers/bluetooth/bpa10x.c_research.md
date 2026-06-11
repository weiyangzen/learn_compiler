# Research: sources/bpf-next/drivers/bluetooth/bpa10x.c

Source group: `group-001071-e77b85f73b7f`
Grouped report: `Docs/researches/groups/group-001071-e77b85f73b7f_research.md`

## `sources/bpf-next/drivers/bluetooth/bpa10x.c`
- Purpose: USB HCI transport for Digianswer/Tektronix BPA 100/105 sniffers, using HCI UART H4-style parsing over USB endpoints and supporting diagnostic/vendor packets.
- Important symbols/configuration: `struct bpa10x_data` holds HCI device, USB anchors, two RX reassembly skbs (indexed by interrupt vs bulk pipe), and an embedded `hci_uart` parser context; `bpa10x_recv_pkts` extends H4 parsing with a `HCI_VENDOR_PKT`; `bpa10x_open` submits one interrupt and one bulk RX URB; `bpa10x_setup` reads a revision string via vendor command `0xfc0e`; `bpa10x_set_diag` toggles sniffer mode.
- Dependencies: USB URBs/anchors, Bluetooth HCI core, H4 receive parser from `hci_uart.h`, and synchronous HCI command helpers.
- Integration role: full HCI USB driver, but architecturally it reuses UART/H4 packet parsing rather than implementing a custom USB framing layer.
- Risks: RX state is split across two `rx_skb` slots keyed by `usb_pipebulk()`; malformed vendor packets are handled via `hci_recv_diag`; transmit path prepends packet type and uses vendor control URBs for commands but bulk URBs for ACL/SCO, so endpoint semantics are transport-specific.
- Study notes: this file is a good example of transport reuse: USB carriage, H4 parser, HCI core registration, and vendor diagnostics are cleanly layered.
