# Research: sources/bpf-next/tools/arch/hexagon/include/uapi/asm/unistd.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/hexagon/include/uapi/asm/unistd.h`
- Purpose: Hexagon syscall feature-selection shim for imported generic `unistd` definitions.
- Important symbols and deps: aliases `sys_mmap2` to `sys_mmap_pgoff`, sets several `__ARCH_WANT_*` toggles, then includes `asm-generic/unistd.h`.
- Integration/risk/study notes: comments explain multiple kernel inclusion modes, so this file must stay macro-safe. It is declarative but ABI-sensitive.
