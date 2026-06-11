# Research: sources/bpf-next/arch/arm/tools/syscallnr.sh

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/tools/syscallnr.sh`
- Shell generator that computes `__NR_syscalls` from the highest syscall number, then rounds upward using an alignment growth rule intended to cover syscall table padding.
- Dependencies are standard shell tools (`grep`, `sort`, `tail`, `basename`, `sed`). The main risk is non-obvious alignment logic: it iterates over all parsed lines but effectively emits the final aligned maximum only, so table format changes or malformed numeric fields could silently skew the generated limit.
