# Research: sources/bpf-next/arch/mips/include/uapi/asm/swab.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/swab.h`
- Purpose: architecture-optimized byte-swap primitives for MIPS UAPI-visible headers.
- Important symbols: `__SWAB_64_THRU_32__`, inline `__arch_swab16`, `__arch_swab32`, optional `__arch_swab64`.
- Dependencies/integration: guarded on ISA revision and `__mips16`; uses inline assembly (`wsbh`, `rotr`, `dsbh`, `dshd`) for compiler-visible optimized swaps.
- Risks/study notes: availability depends on ISA revision/Loongson; code generation and ABI assumptions differ between 32- and 64-bit builds.
