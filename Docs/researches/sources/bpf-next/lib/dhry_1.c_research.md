# Research: sources/bpf-next/lib/dhry_1.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/dhry_1.c`
- Purpose: main benchmark driver and half of the Dhrystone procedures.
- Important symbols: globals `Int_Glob`, `Ch_1_Glob`, static globals like `Ptr_Glob`, `Arr_1_Glob`, `Arr_2_Glob`; local procedures `Proc_1`..`Proc_5`; public `dhry(int n)`.
- Dependencies/configuration: uses `ktime_get()/ktime_ms_delta()` for timing, `kzalloc_obj`/`kfree` for benchmark records, and string helpers for setup and validation.
- Integration role: initializes the benchmark state, runs the Dhrystone loop `n` times, validates final state with debug/error logs, frees state, and returns Dhrystones/sec or `-EAGAIN` if runtime was under 2 seconds.
- Risks/study notes: this is benchmark code, not generic infrastructure; its output is partly self-checking, and the “at least 2 seconds” policy directly shapes caller retry logic.
