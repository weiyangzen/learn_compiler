# Research: sources/bpf-next/include/linux/math64.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/math64.h`
Extends `math.h` with 64-bit division/multiply helpers that vary by `BITS_PER_LONG` and optional `__int128` support. Important symbols are `div_u64_rem`, `div64_u64[_rem]`, `mul_u64_u32_shr`, `mul_u64_u64_shr`, `mul_u64_u32_div`, `mul_u64_add_u64_div_u64()`, and roundup/closest macros for 64-bit division.
Dependencies are architecture-sensitive: `asm/div64.h`, `vdso/math64.h`, and config/compiler support for 128-bit math. Integration role is low-level arithmetic plumbing for timekeeping, networking, MM, etc.; key study risk is that behavior and implementation strategy differ sharply between 32-bit and 64-bit builds, especially for overflow, divide-by-zero, and shift edge cases.
