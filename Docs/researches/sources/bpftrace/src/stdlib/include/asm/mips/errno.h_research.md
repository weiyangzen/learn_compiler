# Research: sources/bpftrace/src/stdlib/include/asm/mips/errno.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/mips/errno.h`
Purpose: provides MIPS ABI-specific errno numbering, which diverges materially from generic Linux after the base range. Important symbols: the MIPS-specific `E*` values and `EDQUOT 1133`. Dependencies: `asm-generic/errno-base.h`. Integration: this is a concrete example of why arch-specific vendored headers are needed for ABI-accurate constants. Risks/study notes: do not assume generic Linux errno numbers when targeting MIPS; this file is numerically special.
