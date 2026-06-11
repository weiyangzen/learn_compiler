# Research: sources/bpf-next/tools/perf/tests/shell/coresight/memcpy_thread/memcpy_thread.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/coresight/memcpy_thread/memcpy_thread.c`
- Purpose: multi-threaded memcpy workload for generating memory-heavy trace.
- Important symbols/config: `struct args` carries loop count and buffer size; `thrfn()` allocates src/dst buffers and repeats `memcpy`; `main()` validates copy size, thread count, and loop count, then spawns up to 256 threads.
- Dependencies/integration: plain pthread workload invoked by CoreSight shell wrappers.
- Risks/study notes: memory is intentionally not freed before exit; range checks are the main guardrail against pathological invocations.
