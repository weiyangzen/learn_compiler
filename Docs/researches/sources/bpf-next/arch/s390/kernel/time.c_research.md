# Research: sources/bpf-next/arch/s390/kernel/time.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/time.c`
- Implements s390 TOD-clock clocksource/clockevent setup plus STP (Server Time Protocol) synchronization, persistent clock reads, and STP sysfs exposure.
- Early init reads PTFF capabilities (`ptff_function_mask`), LPAR offset, and initial leap seconds. Main clocksource is `clocksource_tod`; per-CPU clockevent device is the clock comparator in lowcore.
- `get_phys_clock()` returns external-epoch physical time if sync state is valid; sync validity is tracked per CPU via `clock_sync_word` and global flags.
- STP flow: `stp_reset()` probes control support, `stp_work_fn()` programs/queries STP, `stp_sync_clock()` stop-machines CPUs to apply a synchronized delta, `clock_sync_global/local()` update TOD base, comparator values, and VDSO data.
- Exposes STP state via a dedicated `stp` bus with sysfs attributes like `ctn_id`, `timing_mode`, `leap_seconds`, and writable `online`.
- Risks/study notes: synchronization correctness depends on stop-machine sequencing and per-CPU sync bits; sysfs reads are guarded by `stp_mutex`; several error states deliberately map to `-EAGAIN`/`-EACCES`/`-EOPNOTSUPP` instead of silent fallback.
