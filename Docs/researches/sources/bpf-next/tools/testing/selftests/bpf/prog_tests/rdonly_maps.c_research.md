# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/rdonly_maps.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/rdonly_maps.c`
- Purpose: tests readonly map-driven loop behavior by attaching different raw-tracepoint programs and inspecting `.bss` counters.
- Key symbols/config: subtests `skip_loop`, `part_loop`, `full_loop` each expect specific `iters` and `sum`; BSS struct is written/reset through the `.bss` map before each attach/run.
- Dependencies/integration: raw object `test_rdonly_maps.bpf.o`, `.bss` map lookup/update, raw tracepoint attach to `sys_enter`.
- Risks/study notes: reuses one loaded object and swaps programs by name, so state reset via `.bss` map is essential to isolate subtests.
