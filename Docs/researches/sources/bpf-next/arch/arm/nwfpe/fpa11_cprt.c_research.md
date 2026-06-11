# Research: sources/bpf-next/arch/arm/nwfpe/fpa11_cprt.c

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/fpa11_cprt.c`
Purpose: emulation of FP register-transfer, convert, compare, and FPSR transfer instructions. Important symbols: `EmulateCPRT`, `PerformFLT`, `PerformFIX`, and `PerformComparison`; comparison logic supports both basic and exception-raising variants. Dependencies/integration: uses FPA11 register typing, SoftFloat conversions/comparisons, FPSR condition-code helpers, and optional extended-precision support. Risks/study notes: NaN/unordered handling and the `BIT_AC` alternate carry semantics are subtle and architecture-observable.
