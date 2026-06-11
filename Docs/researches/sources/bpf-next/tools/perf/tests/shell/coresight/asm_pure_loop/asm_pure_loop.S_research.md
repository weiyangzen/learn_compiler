# Research: sources/bpf-next/tools/perf/tests/shell/coresight/asm_pure_loop/asm_pure_loop.S

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/coresight/asm_pure_loop/asm_pure_loop.S`
- Purpose: hand-written AArch64 program for trace-decoder validation.
- Important symbols/config: `_start` initializes registers, executes a loop with `nop`s, a conditional indirect branch to `skip`, then exits via syscall `93`.
- Dependencies/integration: consumed by the CoreSight shell test and built statically without libc.
- Risks/study notes: instruction layout is the test data; even small edits change expected trace characteristics.
