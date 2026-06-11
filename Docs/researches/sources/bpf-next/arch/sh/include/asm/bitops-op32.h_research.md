# Research: sources/bpf-next/arch/sh/include/asm/bitops-op32.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/bitops-op32.h`
Purpose: SH-2A optimized non-atomic bitops using byte-granular `bset.b/bclr.b/bxor.b` when bit numbers are compile-time constants. Key symbols: `BYTE_NUMBER`, `BYTE_OFFSET`, `arch___set/clear/change_bit`, `arch___test_and_*`. Dependencies/integration: paired with generic atomic bitops in SH2A builds. Risks/study notes: constant and non-constant paths differ significantly; endian-specific byte swizzling is encoded here.
