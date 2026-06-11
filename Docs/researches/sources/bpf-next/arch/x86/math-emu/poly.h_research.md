# Research: sources/bpf-next/arch/x86/math-emu/poly.h

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/poly.h`
- Purpose: Shared definitions for high-precision polynomial/fixed-point helper code.
- Important symbols: `Xsig`, fixed-point helper prototypes, macros `LL_MSW`, `MK_XSIG`, `XSIG_LL`, and inline helpers `mul_32_32`, `add_Xsig_Xsig`, `add_two_Xsig`, `negate_Xsig`.
- Dependencies/integration: Consumed by `poly_*` C files and supporting asm helpers.
- Risks/study notes: This header defines the 12-byte significand model used to extend precision beyond 64 bits. The inline asm helpers are performance-oriented and assume 32-bit x86 register conventions.
