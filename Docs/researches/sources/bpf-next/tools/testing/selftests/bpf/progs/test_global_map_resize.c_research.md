# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_map_resize.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_map_resize.c`
This validates resizable global data sections, including `.bss`, custom `.data.*`, percpu-like arrays, and interaction with `__kconfig` externs and struct_ops. Important symbols are `bss_array_len`, `data_array_len`, flexible trailing arrays like `array[1]` and `my_array[1]`, plus `st_ops_resize` in `.struct_ops.link`. The integration role is loader-side data-section resizing and BTF fixup safety; study the comments about nonresizable custom sections and the old free-after-use regression.
