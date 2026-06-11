# Research: sources/bpf-next/arch/mips/math-emu/dp_tint.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_tint.c`
Purpose: converts double precision to signed 32-bit integer with IEEE exception semantics. It handles NaN/INF/overflow, performs rounding according to `ieee754_csr.rm`, and raises `INEXACT` or `INVALID_OPERATION` as needed. Integration role is helper for `cvt.w.d` and related ops.
