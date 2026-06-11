# Research: sources/bpf-next/tools/perf/tests/shell/coresight/thread_loop/thread_loop.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/coresight/thread_loop/thread_loop.c`
- Purpose: lightweight threaded busy-loop workload, optionally printing thread IDs for trace correlation.
- Important symbols/config: defines `gettid()` via syscall; `thrfn()` prints the TID when `SHOW_TID` is set, then runs an inline-asm increment loop; `main()` validates thread/loop counts and spawns workers.
- Dependencies/integration: used by TID-verification shell tests and CoreSight AUX decoders.
- Risks/study notes: the inline asm is intentionally simple to make trace-to-thread matching easier.
