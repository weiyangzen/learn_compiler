# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_skeleton.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_skeleton.c`
Canonical skeleton/global-data selftest covering `.data`, `.bss`, `.rodata`, dynamic rodata/data sections, `__kconfig` externs, huge arrays, read-mostly data, and a non-mmapable custom data section with a backing map update. Important symbols are `in*`/`out*`, `in_dynarr_sz`, `out_dynarr`, `read_mostly_var`, `huge_arr`, `zero_key/zero_value`, and `my_map`. It integrates as a dense libbpf skeleton and global-data relocation test; study it as the reference object for many generated skeleton features.
