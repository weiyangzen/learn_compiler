# Research: sources/bpf-next/tools/perf/tests/shell/coresight/unroll_loop_thread/unroll_loop_thread.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/coresight/unroll_loop_thread/unroll_loop_thread.c`
- Purpose: generates extremely long straight-line instruction runs to stress CoreSight trace capture/decoding.
- Important symbols/config: `thrfn()` executes nested macro-expanded inline asm, effectively huge repeated `add` sequences inside a 10,000-iteration loop; `main()` spawns up to 256 threads.
- Dependencies/integration: workload for `unroll_loop_thread_10.sh`.
- Risks/study notes: the unrolled asm is the interesting artifact; value computation is irrelevant, instruction volume is the point.
