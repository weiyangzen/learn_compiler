# Research: sources/bpf-next/arch/powerpc/include/asm/asm-prototypes.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/asm-prototypes.h`
Purpose: Declares C prototypes for exported or cross-language assembly symbols so modversioning and type checking can see them.

Important symbols/configuration: Ultravisor `ucall_norets`, OPAL `__opal_call`, runtime helpers (`__bswapdi2`, shifts, compares), tracing `_mcount`, TM helpers, KVM TM/guest entry helpers, DABR setters. Some functions become inline stubs when config disables support.

Dependencies: Many arch headers (`cacheflush`, `checksum`, `epapr_hcalls`, `dcr`, `mmu_context`, `ultravisor-api`) plus config guards.

Integration role: ABI bridge between assembly implementations and C callers/modules.

Risks: Prototype drift here vs assembly implementation causes silent ABI or modversion breakage. Variadic ultravisor entry is especially sensitive.

Study notes: Good map of exported low-level entry points.
