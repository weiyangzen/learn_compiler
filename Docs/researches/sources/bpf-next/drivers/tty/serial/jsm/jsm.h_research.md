# Research: sources/bpf-next/drivers/tty/serial/jsm/jsm.h

Source group: `group-003382-f391d794ea72`
Grouped report: `Docs/researches/groups/group-003382-f391d794ea72_research.md`

## `sources/bpf-next/drivers/tty/serial/jsm/jsm.h`
- Purpose: shared internal header for Digi JSM Classic/Neo drivers.
- Important symbols/config: debug mask enum and `jsm_dbg()`, board/channel limits (`MAXPORTS`, queue sizes), PCI IDs, board type/state constants, backend vtable `struct board_ops`, state structs `struct jsm_board` and `struct jsm_channel`, Classic and Neo UART register layouts, and many Exar-specific FIFO/flow-control constants.
- Dependencies: kernel/tty/serial-core types plus backend files that fill `board_ops`. Hardware register structs here are directly consumed by `jsm_cls.c` and `jsm_neo.c`.
- Integration role: centralizes the driver’s internal ABI: board discovery fills `jsm_board`, tty/port glue uses `jsm_channel`, and backend implementations are selected via `bd_ops`.
- Risks: this header exposes a lot of mutable shared state and flag bits; concurrency depends on callers respecting `ch_lock`, `bd_intr_lock`, and serial-core locking. The mixed use of `u64` for MMIO base addresses and counters reflects both hardware mapping and large lifetime stats.
- Study notes: understand `board_ops` first; it defines the exact seam between common code and Classic/Neo-specific UART behavior.
