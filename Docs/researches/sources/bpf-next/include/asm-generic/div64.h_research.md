# Research: sources/bpf-next/include/asm-generic/div64.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/div64.h`
- Purpose: generic `do_div()` implementation and constant-divisor optimization for 32-bit systems.
- Key symbols/config: 64-bit simple `do_div`; 32-bit `__div64_const32`, `__arch_xprod_64`, extern `__div64_32`; heavy use of `ilog2`, `is_power_of_2`, and compile-time specialization.
- Dependencies/integration: central arithmetic helper for code needing 64/32 division without native support.
- Risks/study notes: `do_div(n, base)` evaluates `n` multiple times; 32-bit path is subtle and performance-oriented, with overflow/bias logic that is easy to misread but ABI-visible in generated code.
