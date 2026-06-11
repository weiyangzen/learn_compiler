# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/linked_vars2.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_vars2.c`
Purpose: second half of the variable-linking tests. It supplies the strong `CONFIG_BPF_SYSCALL` extern, `__start_BTF` ksym, losing weak data/rodata definitions, and uses `get_data_res()` from `.text`. Integration role: together with file 1, this validates merged symbol strength and cross-object relocation in BSS/data/rodata.
