# Research: sources/bpf-next/arch/mips/kernel/syscalls/syscallnr.sh

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/syscalls/syscallnr.sh`
- Purpose: generate a header containing only `__NR_<PREFIX>_Linux_syscalls`, ie the total syscall count for a filtered ABI set.
- Important symbols/logic: parses input args `in/out/abis/prefix`, derives a file guard from output name, filters table lines with `grep -E`, sorts numerically, walks the final syscall number to compute `nxt=nr+1`, and writes a small C header.
- Dependencies/integration: invoked by the Makefile’s `cmd_sysnr`; depends on table format consistency and shell tools (`grep`, `sort`, `basename`, `sed`, `tr`).
- Risks: assumes sorted numeric syscall numbering with no nonterminal holes relevant to counting; only the highest matching number matters, not the actual number of assigned syscalls.
- Study notes: despite its name, it does not emit per-syscall macros, only the count macro.
