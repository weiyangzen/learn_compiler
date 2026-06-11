# Research: sources/bpf-next/arch/x86/kernel/tsc_sync.c

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kernel/tsc_sync.c`
Purpose: validates and repairs inter-CPU TSC synchronization, especially via `MSR_IA32_TSC_ADJUST`, and periodically rechecks for firmware-induced drift.

- Important symbols: per-CPU `struct tsc_adjust`, global `tsc_async_resets`, timer `tsc_sync_check_timer`, SMP test state `start_count`, `stop_count`, `test_runs`, `max_warp`, `random_warps`.
- Adjustment logic: `tsc_store_and_check_tsc_adjust()` records boot values, normalizes package-local CPUs, and optionally skips expensive warp tests when `TSC_ADJUST` is sufficient.
- Warp test: `check_tsc_warp()` runs a two-CPU spinlock-based measurement loop and detects backwards TSC movement; `check_tsc_sync_source()` and `check_tsc_sync_target()` coordinate retries and compensation.
- Integration: called from TSC init/resume paths in `tsc.c`; can ultimately schedule `mark_tsc_unstable("check_tsc_sync_source failed")`.
- Config split: non-SMP build only stores/sanitizes adjust MSR; SMP build includes package comparison, active synchronization, and retry-based correction.
- Risks: logic assumes only two CPUs participate and relies on boot/hotplug serialization; false positives/negatives are possible under unusual firmware, NMI timing, or asynchronous socket reset behavior.
- Study notes: distinguish three layers: boot-value sanity, periodic MSR verification, and active warp measurement.
