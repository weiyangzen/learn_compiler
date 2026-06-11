# Research: sources/bpftrace/src/stdlib/include/asm/mips/bitsperlong.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/mips/bitsperlong.h`
Purpose: MIPS width header tying `__BITS_PER_LONG` to `_MIPS_SZLONG`. Important symbols/configuration: `_MIPS_SZLONG` passthrough plus generic fallback include. Dependencies: `asm-generic/bitsperlong.h` and MIPS toolchain macros. Integration: captures a real arch-specific width rule rather than compiler autodetection. Risks/study notes: MIPS has multiple ABIs, so using `_MIPS_SZLONG` is essential for correctness.
