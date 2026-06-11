# Research: sources/bpf-next/arch/x86/math-emu/mul_Xsig.S

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/mul_Xsig.S`
- Purpose: Fixed-point multiply helpers for `Xsig` by 32-bit, 64-bit, and 96-bit operands.
- Important symbols: `mul32_Xsig`, `mul64_Xsig`, `mul_Xsig_Xsig`.
- Dependencies/integration: Used by polynomial/transcendental routines via declarations in `poly.h`.
- Risks/study notes: The helpers intentionally return unrounded, possibly slightly inaccurate low bits, which callers are expected to tolerate. All three routines overwrite the destination in place.
