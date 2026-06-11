# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/linked_vars1.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_vars1.c`
Purpose: first half of linked-variable relocation tests. It uses `__kconfig` externs, a weak `__ksym`, BSS/data/rodata globals including weak winners, externs from file 2, and computes outputs through both direct access and `get_bss_res()` to ensure relocations also work in `.text`. Risk focus is strong/weak resolution across special sections.
