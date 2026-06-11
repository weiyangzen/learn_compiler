# Research: sources/bpf-next/arch/parisc/kernel/syscalls/syscall.tbl

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/syscalls/syscall.tbl`
- Purpose/integration: Single source of truth for PA-RISC syscall numbering and native/compat entrypoint selection across common/32/64 ABIs.
- Key symbols/deps/risks/study notes: the table wires many arch wrappers from `sys_parisc.c`/`sys_parisc32.c` and several compat entrypoints into generated headers consumed by `syscall.S`. Study points are arch-specific wrappers like `parisc_madvise`, split-argument syscalls, and reserved ranges; any renumbering or entry mismatch is an ABI break.
