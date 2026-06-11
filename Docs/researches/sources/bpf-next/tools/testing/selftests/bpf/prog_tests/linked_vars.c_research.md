# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/linked_vars.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/linked_vars.c`
- Purpose: tests link-time resolution of BSS/data/rodata globals, including weak symbol winner selection across linked BPF objects.
- Important symbols/config: pre-load initialization of `input_bss1/2` and `input_bss_weak`; post-trigger assertions distinguish BSS sums and “winner” constants from data (`10`) and rodata (`100`).
- Dependencies/integration: uses `linked_vars__open()`, mutates skeleton `.bss` before `linked_vars__load()`, then attaches and triggers via `SYS_getpgid`.
- Risks/study notes: assertions encode specific linker precedence behavior; good file to study when learning how libbpf skeleton sections expose mutable pre-load globals.
