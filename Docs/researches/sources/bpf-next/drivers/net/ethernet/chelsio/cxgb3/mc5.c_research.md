# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/mc5.c

Source group: `group-002430-2b840a6f6ff1`
Grouped report: `Docs/researches/groups/group-002430-2b840a6f6ff1_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/mc5.c`
- Purpose: initializes and services the MC5 TCAM block used for routing/filter/server lookup state.
- Important symbols/configuration: supports two TCAM part types, `IDT75P52100` and `IDT75N43102`, with distinct DBGI command sets and register layouts. `t3_mc5_prep()` discovers part type and size from `A_MC5_DB_CONFIG`; `t3_mc5_init()` programs table partitions for routes, filters, and servers.
- Initialization flow: `mc5_dbgi_mode_enable()` switches hardware to debug interface mode, then `init_idt52100()` or `init_idt43102()` programs command opcodes, GMRs, SCR/LAR, and clears/initializes mask/data arrays via `init_mask_data_array()`. `mc5_dbgi_mode_disable()` restores M-Bus mode with parity/compression flags.
- Dependencies: pure hardware programming layer built on `t3_read_reg()`, `t3_write_reg()`, `t3_wait_op_done()`, and error logging macros from `common.h`/`regs.h`.
- Interrupt/error handling: `t3_mc5_intr_handler()` accumulates parity/search/queue error stats, logs alerts, and escalates fatal conditions (`MC5_INT_FATAL`) to `t3_fatal_err()`.
- Integration role: the main driver exposes MC5 sizing via sysfs and uses `t3_mc5_size()`-derived capacity calculations when validating filter/server counts. Offload TID range calculations also depend on MC5 partitioning.
- Risks: the hardware programming is highly part-specific; wrong GMR or mask initialization would break lookup semantics silently. `t3_mc5_init()` rejects invalid partition sums, but the rest of the logic assumes hardware register contents and part-size decoding are trustworthy.
- Study notes: the most important abstraction is that MC5 capacity is subdivided into routing, filter, and server regions, and that initialization is done through a device-specific debug command path rather than ordinary memory writes.
