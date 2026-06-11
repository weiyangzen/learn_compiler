# Research: sources/bpf-next/arch/x86/math-emu/div_Xsig.S

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/div_Xsig.S`
- Purpose: 96-bit fixed-point divide used by transcendental/polynomial helpers.
- Important symbols: `div_Xsig`, stack/static temporaries `FPU_accum_*` and `FPU_result_*`, `PARANOID` bug labels reporting `EX_INTERNAL|0x240..0x242`.
- Dependencies/integration: Uses emulator calling conventions/macros from `fpu_emu.h` and exception dispatch via `EXCEPTION`.
- Risks/study notes: The algorithm intentionally returns a half-scaled result to avoid overflow and is documented as not fully exact to 96 bits. `NON_REENTRANT_FPU` switches between stack-local and static storage, which is a major concurrency concern.
