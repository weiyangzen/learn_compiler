# Research: sources/bpf-next/arch/sparc/lib/NGbzero.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NGbzero.S`
Niagara-family memset/bzero/clear_user implementation plus embedded `niagara_patch_bzero`. `NGmemset` constructs the repeated byte pattern then falls into `NGbzero`; `NGbzero` switches `%asi` between plain and block-init modes, handles alignment/tiny/medium/big cases, and `NGclear_user` chooses AIUS-specific ASIs when already in user mode. Dependencies are `asm/asi.h` and hidden fixup/return helper labels such as `__retl_o1_asi`; risk is that fault recovery and `%asi` restoration rely on nonlocal naming conventions.
