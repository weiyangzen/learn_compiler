# Research: sources/bpf-next/drivers/tty/serial/jsm/jsm_neo.c

Source group: `group-003382-f391d794ea72`
Grouped report: `Docs/researches/groups/group-003382-f391d794ea72_research.md`

## `sources/bpf-next/drivers/tty/serial/jsm/jsm_neo.c`
- Purpose: Neo-board backend for JSM, targeting Exar XR17C15x-style UARTs with larger FIFOs and extended interrupt/status handling.
- Important symbols/config: `neo_pci_posting_flush()`, flow-control helpers (`neo_set_*_flow_control`), burst RX/TX FIFO movers, interrupt decoders `neo_parse_isr()` and `neo_parse_lsr()`, line programming in `neo_param()`, top-level ISR `neo_intr()`, and exported `jsm_neo_ops`.
- Dependencies: `jsm.h`, serial/UART constants, MMIO byte and block I/O (`memcpy_fromio`, `memcpy_toio`), tty state, and common channel setup from the unseen shared code.
- Integration role: fulfills `board_ops` for Neo hardware. Compared with Classic, it uses wider FIFOs, a 32-bit board interrupt summary register, special handling for Exar FIFO count quirks, and explicit PCI posting flushes after control writes.
- Risks: several hardware-workaround paths are called out explicitly: bogus RX FIFO counts, occasional wrong interrupt type reports, and the need to zero `EFR` before reprogramming. RX buffering mixes bulk FIFO reads with bytewise cleanup on error, so queue accounting correctness matters. Like the Classic backend, modem-change handling should be reviewed carefully for correct CTS/DCD callbacks.
- Study notes: the key Neo-specific concepts are the 32-bit global interrupt word and burst FIFO accessors. Start with `neo_intr()` to see how board-level interrupt routing feeds into per-channel RX/TX/modem handlers.
