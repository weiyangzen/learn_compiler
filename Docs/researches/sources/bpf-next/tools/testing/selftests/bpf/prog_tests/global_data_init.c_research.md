# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/global_data_init.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/global_data_init.c`
Purpose: tests libbpf’s pre-load override of internal datasec initial values and rejection rules. Important symbols are `bpf_map__set_initial_value()`, lookup of `.rodata`, and the sequence “set before load, verify after load, reject after load”. Dependencies: `test_global_data.bpf.o` opened via `bpf_object__open_file()`. Risks/study notes: wrong-size initialization is deliberately rejected, and this file is about object/map setup semantics rather than BPF execution.
