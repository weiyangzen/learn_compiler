# Research: sources/bpf-next/arch/x86/include/asm/div64.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/div64.h`
- Purpose: x86-optimized division/multiply helpers, with radically different 32-bit vs 64-bit implementations.
- Important symbols: 32-bit `do_div`, `div_u64_rem`, optional `mul_u32_u32`, `add_u64_u32`; 64-bit `mul_u64_add_u64_div_u64`, `mul_u64_u32_div`.
- Dependencies/integration: used across timing/accounting/math code; 32-bit version overrides generic `__div64_32`.
- Risks/study notes: `do_div` mutates dividend in place and returns remainder, which is a notorious kernel API quirk; 64-bit helper notes possible `#DE` overflow on oversized quotient.
