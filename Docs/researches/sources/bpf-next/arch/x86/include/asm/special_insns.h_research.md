# Research: sources/bpf-next/arch/x86/include/asm/special_insns.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/special_insns.h`
- Consolidated low-level special-instruction wrappers: CR reads/writes, PKRU, `wbinvd/wbnoinvd`, cache flush ops, shadow-stack write, `serialize`, `movdir64b`, `enqcmds`, and `tile_release`.
- Integration spans MMU, cache/TLB management, protection keys, CET, DMA submission, and architecture feature usage. High risk: many helpers are raw hardware instructions with minimal safety net, several use `alternative()` patching, and comments document non-obvious ordering/privilege constraints.
