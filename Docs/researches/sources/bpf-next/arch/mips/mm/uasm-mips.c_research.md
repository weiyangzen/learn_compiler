# Research: sources/bpf-next/arch/mips/mm/uasm-mips.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/uasm-mips.c`
- Purpose: classic MIPS ISA encoding backend for the micro-assembler, including MIPSr6 opcode differences.
- Important symbols/config: `insn_table[]` covers the supported instruction subset; `M6()` handles R6 encodings such as `cache/ll/sc/pref`; `build_insn()` emits the final word; `__resolve_relocs()` patches PC16 branches.
- Dependencies/integration: paired with shared `uasm.c` helpers and used heavily by `tlbex.c` and the BPF JIT emit wrappers.
- Risks/study notes: support varies by `CONFIG_CPU_MIPSR6`; unsupported abstract instructions panic at build time.
