# Research: sources/bpf-next/drivers/media/rc/mceusb.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/mceusb.c`
Purpose: full USB driver for Windows Media Center/eHome infrared transceivers, covering receive, transmit/blaster, device init, protocol quirks, wake/status queries, and many vendor-branded variants. Important symbols include the large USB ID/model tables, `struct mceusb_dev`, packet-format constants, `mceusb_tx_ir()`, `mceusb_process_ir_data()`, command helpers, deferred error recovery, and `mceusb_init_rc_dev()` that wires rc-core capabilities and default map selection (often `RC_MAP_RC6_MCE`, sometimes `RC_MAP_TIVO`/others). Dependencies span USB core, workqueues, rc-core raw IR APIs, device model, and vendor-specific emulator command protocol. Risks/study notes: this is protocol/transport heavy code with many hardware generations and inverted TX-mask quirks; parsing accepts IR data across URBs but rejects spanning command responses, and error recovery around endpoint halts/reset is an important integration hotspot.
