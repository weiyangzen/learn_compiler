# Research: sources/bpf-next/arch/arm64/include/asm/assembler.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/assembler.h`
- Purpose: central arm64 assembly support header providing aliases, barriers, addressing helpers, cache/TLB macros, frame macros, alternatives wrappers, MMU helpers, and many common routines.
- Important symbols/config: `CPU_BE/CPU_LE`, `adr_l`/`ldr_l`, per-CPU accessors, cache maintenance macros, `frame_push/pop`, `phys_to_ttbr`, `set_sctlr*`, BTI/property-note emitters, Spectre-BHB mitigation helpers. Dependencies are broad: alternatives, bug/extable support, cpufeatures, page tables, thread info, debug monitors. Risks/study notes: many macros encode subtle ABI contracts (frame layout, clobbers, section emission, alternative lengths); this is foundational infrastructure, so downstream assembly must use it consistently rather than duplicating logic.
