# Research: sources/bpf-next/drivers/i2c/busses/scx200_acb.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/scx200_acb.c`
- Purpose: ACCESS.bus/SMBus driver for NatSemi SCx200 and AMD CS5535/5536 hardware using a polled software state machine over legacy I/O ports.
- Important symbols/config: `enum scx200_acb_state`, register bits (`ACBST_*`, `ACBCTL*`), module param array `base[]`, and per-interface state in `struct scx200_acb_iface`.
- Dependencies: I/O port region reservation, optional platform device for PCI-based exposure, ISA scanning via `pci_dev_present()`, and SMBus-only `i2c_algorithm.smbus_xfer`.
- Integration role: creates adapters either from configured ISA bases or from a platform device resource; transactions run synchronously by issuing START and repeatedly polling `ACBST`.
- Risks: polling/state-machine approach is timing-sensitive and fully synchronous; errors set `needs_reset`, causing controller reinitialization before future transfers.
- Study notes: `scx200_acb_machine()` is the protocol engine; each polled status byte advances address, command, repeated-start, read, or write phases until `state_idle`.
