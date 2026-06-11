# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/global_data.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/global_data.c`
Purpose: validates relocation and runtime visibility of `.bss`, `.data`, `.rodata`, and internal read-only map behavior. Key helpers are `test_global_data_number()`, `test_global_data_string()`, `test_global_data_struct()`, and `test_global_data_rdonly()`, all reading back map contents populated by `test_global_data.bpf.o`. Dependencies: direct object loading with `bpf_prog_test_load()`, test maps `result_*`, and internal datasec map lookup by ELF names. Risks/study notes: this is a pure ABI/relocation test; `.rodata` update is expected to fail with `EPERM`.
