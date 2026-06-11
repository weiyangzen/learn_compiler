# Research: sources/bpf-next/arch/mips/include/asm/div64.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/div64.h`
- Purpose: 32-bit MIPS fast-path for 64/32 division, then falls back to generic helpers.
- Important symbols/config: `do_div64_32()` hand-written inline asm long division; `__div64_32()` uses high-word predivision then updates `*n` with quotient and returns remainder.
- Dependencies/integration/risk: only active when `BITS_PER_LONG == 32`; includes `asm-generic/div64.h` for higher-level API. Risk is assembly complexity and register constraints; comments note no overflow traps.
