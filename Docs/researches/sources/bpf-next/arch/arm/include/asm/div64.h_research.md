# Research: sources/bpf-next/arch/arm/include/asm/div64.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/div64.h`
Purpose: ARM overrides for 64/32 division and cross-product math. Important symbols are `__div64_32()` with nonstandard register calling convention into `__do_div64`, OABI-vs-EABI `do_div` behavior, and optimized `__arch_xprod_64()`. Depends on `__asmeq`, generic `div64.h`, and ABI/performance configs; this accelerates common 64-bit arithmetic on 32-bit ARM. Risks/study: register conventions are fragile and assembly-coupled, and OABI forces out-of-line division due to register pressure.
