# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan743x_ptp.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan743x_ptp.c`
- Purpose and symbols: LAN743x PTP/1588 implementation for the PCI Ethernet driver: clock read/set/step/adjfine, GPIO/PTP pin muxing, PEROUT/EXTTS, TX/RX timestamp plumbing, ISR/aux worker, and `hwtstamp_{get,set}`. Key state flows through `struct lan743x_ptp`, `struct lan743x_gpio`, `ptp_clock_info`, CSR helpers from `lan743x_main.h`, and adapter split paths for legacy devices vs `is_pci11x1x`.
- Integration, risks, study notes: tightly coupled to Linux PTP core, skb timestamp APIs, and LAN743x register programming. Notable constraints are queue depth `LAN743X_PTP_NUMBER_OF_TX_TIMESTAMPS == 4`, only 2 event channels, limited pulse widths, and EXTS only on PCI11x1x. Visible risk areas: manual queue accounting across `pending_tx_timestamps`/queue sizes, `settime64` lacks an explicit `tv_nsec < 1e9` check, and several operations depend on callers honoring the request/unrequest timestamp contract.
