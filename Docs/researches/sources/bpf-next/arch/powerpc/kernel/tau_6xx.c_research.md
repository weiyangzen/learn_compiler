# Research: sources/bpf-next/arch/powerpc/kernel/tau_6xx.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/tau_6xx.c`
- Purpose: thermal assist unit management for CPUs with TAU support, tracking a temperature window and adjusting thresholds over time.
- Important symbols/config: per-CPU `tau[]`, `set_thresholds()`, `TAUupdate()`, optional interrupt handler `TAUException`, `tau_timeout()`, workqueue loop `tau_work_func()`, `TAU_init()`, and exported readers `cpu_temp_both()`, `cpu_temp()`, `tau_interrupts()`. Tunables are compile-time constants like `step_size`, `window_expand`, `shrink_timer`, `min_window`.
- Dependencies: THRM SPRs, CPU feature/platform checks (`CPU_FTR_TAU`, `cur_cpu_spec->platform`), per-CPU execution via `on_each_cpu()`, ordered workqueue.
- Integration role: background thermal monitoring/threshold maintenance for older PPC parts, using either interrupts or polling-style workqueue updates.
- Risks: global behavior is heuristic; constants are hard-coded and comments explicitly call out TODOs/calibration gaps. The workqueue requeues itself forever once initialized.
- Study notes: the code does not report an actual calibrated temperature sensor reading; it manages an adaptive threshold window and exposes midpoint/window bounds.
