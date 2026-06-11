# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_data.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_data.c`
Global-data relocation test that exercises `.bss`, `.data`, and `.rodata` variables, strings, structs, and function-local statics, then exports them to result maps. Important symbols are `result_number`, `result_string`, `result_struct`, the various `num*`, `str*`, and `struct*` globals, and the `test_reloc` macro. It integrates as libbpf global-data relocation coverage; study the mutating cases (`num4`, `str1`, `str2`) and mixed use of const vs mutable storage.
