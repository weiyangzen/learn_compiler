# Research: sources/bpf-next/arch/openrisc/include/asm/text-patching.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/text-patching.h`
- Purpose: public declaration for runtime single-instruction patching.
- Important symbols: `int patch_insn_write(void *addr, u32 insn);`
- Dependencies/integration: used by jump-label support and likely other runtime text modifiers.
- Risks/study notes: contract is minimal; callers must know instruction encoding and alignment rules from implementation.
