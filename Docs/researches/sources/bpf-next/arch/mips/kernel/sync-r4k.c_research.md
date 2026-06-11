# Research: sources/bpf-next/arch/mips/kernel/sync-r4k.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/sync-r4k.c`
- Purpose: synchronize per-CPU Count registers during secondary CPU bring-up by measuring and compensating counter “warps”.
- Important symbols: `check_counter_warp()`, `check_counter_sync_source()`, `synchronise_count_slave()`, global atomics `start_count/stop_count/test_runs`, and shared `sync_lock`.
- Dependencies/integration: uses CP0 Count/Compare, `mips_hpt_frequency`, SMP function calls, watchdog touching, and is invoked from the generic secondary startup path in `smp.c`.
- Risks: assumes a two-CPU handshake (`cpus = 2`) for each test, with retries limited by `NR_LOOPS`; writes directly to Count to compensate skew; random backward warps are treated as terminal failure.
- Study notes: this is calibration/diagnostic logic for hardware timer coherence, not general timekeeping.
