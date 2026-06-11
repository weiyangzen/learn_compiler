# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/apply.c

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/apply.c`
Purpose: Compatibility-layer state machine that stages overlay/manager configuration changes, writes DISPC shadow registers, and synchronizes GO/vsync/manual-update behavior.

Important symbols/configuration: `struct ovl_priv_data` and `struct mgr_priv_data` implement multi-level cached state (`user_info` -> `info` -> shadow/HW dirty flags), enable state, FIFO thresholds, timings, LCD config, and manual-update framedone callbacks. Global `dss_data` tracks all overlay/manager private state and IRQ registration. Locking is split between `data_lock` (spinlock for shared state) and `apply_lock` (mutex for blocking flows). Key flows: `omap_dss_mgr_apply()`, `dss_mgr_enable_compat()`, `dss_ovl_enable()`, `dss_write_regs()`, `dss_set_go_bits()`, and the ISR `dss_apply_irq_handler()`.

Dependencies: Relies heavily on DSS core helpers (`omap_dss_get_overlay*`, manager/overlay lists), feature queries, and DISPC primitives from `dispc.c` / `dispc-compat.h` such as `dispc_ovl_setup()`, `dispc_mgr_go()`, irq wait helpers, and runtime state queries.

Integration role: This is the bridge between legacy DSS API consumers and modernized lower-level hardware programming. It owns the sequencing that lets users set overlay/manager state asynchronously, then commit safely on VSYNC/FRAMEDONE boundaries.

Risks: Concurrency is the central hazard. Correctness depends on dirty-flag transitions, GO/busy tracking, and ISR-driven shadow clearing. Manual-update and auto-update paths differ materially; manager/overlay detach can fail if pending “extra_info” updates still need hardware propagation. Timeouts often degrade to warnings rather than hard failure, which can hide partially applied state.

Study notes: Start with the comment block describing four cache levels; that mental model explains nearly the entire file. Then trace one overlay change through `set_info` -> `apply` -> `write_regs` -> `GO` -> ISR shadow clear.
