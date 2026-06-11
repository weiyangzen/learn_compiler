# Research: sources/bpf-next/init/calibrate.c

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/init/calibrate.c`
- Purpose: generic boot-time loops-per-jiffy calibration.
- Important symbols: globals `lpj_fine`, `preset_lpj`; boot param parser `lpj_setup`; calibration paths `calibrate_delay_direct()`, `calibrate_delay_converge()`, weak hooks `calibrate_delay_is_known()` and `calibration_delay_done()`, per-CPU `cpu_loops_per_jiffy`, and main entry `calibrate_delay()`.
- Dependencies/integration: uses timer/jiffies infrastructure, optional `read_current_timer()` via `ARCH_HAS_READ_CURRENT_TIMER`, SMP CPU IDs, and sets global `loops_per_jiffy`.
- Risks: direct calibration explicitly tries to filter SMI/asynchronous noise, but still may fail and fall back. `printed` is static-global, so only first calibration prints the full message even on later CPUs.
- Study notes: the code prefers preset, timer-derived, or arch-known values before active calibration; that order matters for boot speed and correctness.
