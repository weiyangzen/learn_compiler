# Research: sources/bpf-next/arch/arm/nwfpe/fpa11_cpdo.c

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/fpa11_cpdo.c`
Purpose: precision-selection wrapper for arithmetic CPDO emulation. Important symbols: `EmulateCPDO`; it derives destination precision, selects working precision from operands/constants, populates `roundingData`, dispatches to `SingleCPDO`/`DoubleCPDO`/`ExtendedCPDO`, then coerces the result back to destination precision if needed. Dependencies/integration: relies on `FPA11` type tags and SoftFloat conversion helpers. Risks/study notes: post-op narrowing and exception raising are centralized here, so precision bugs usually surface in this file rather than the per-precision workers.
