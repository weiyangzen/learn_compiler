# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/global_map_resize.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/global_map_resize.c`
Purpose: exercises libbpf resizing of global datasec maps before load, including valid `.bss`/`.data` growth and invalid cases that clear BTF metadata. Important symbols are `bpf_map__set_value_size()`, `bpf_map__initial_value()`, and BSS/rodata coordination fields `pid`, `bss_array_len`, `data_array_len`. Dependencies: `test_global_map_resize.skel.h`, possible-CPU count for percpu array sizing, and host-trigger syscalls. Risks/study notes: valid resize preserves prewritten initial values; invalid resize succeeds structurally but drops BTF key/value type IDs, which is the behavior under test.
