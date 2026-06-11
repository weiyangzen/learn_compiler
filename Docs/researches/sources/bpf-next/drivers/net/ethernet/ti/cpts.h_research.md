# Research: sources/bpf-next/drivers/net/ethernet/ti/cpts.h

Source group: `group-002667-a5862975ae1d`
Grouped report: `Docs/researches/groups/group-002667-a5862975ae1d_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpts.h`
- Purpose: public CPTS register definitions, bitfields, core structs, and exported API/stub layer.
- Important symbols: `struct cpsw_cpts` is the MMIO layout; `struct cpts_event` and `struct cpts` hold FIFO, PHC, tx queue, and clock state; event types are `CPTS_EV_*`.
- Configuration: gated by `CONFIG_TI_CPTS`; non-enabled builds get inline no-op stubs so MAC drivers can compile without CPTS support.
- Dependencies: Linux clock, device tree, PTP, timecounter, skb, and ptp-classification headers.
- Integration role: contract between CPTS core and MAC drivers. `cpts_can_timestamp()`, `cpts_set_irqpoll()`, `cpts_create()/register()` are the main integration points.
- Risks: `struct cpts` exposes a lot of mutable shared state, so callers must respect locking expectations from the implementation; register/bitfield correctness is ABI-relevant for the hardware block.
- Study notes: this header is the map needed to understand all CPTS register accesses and the compile-time fallback behavior.
