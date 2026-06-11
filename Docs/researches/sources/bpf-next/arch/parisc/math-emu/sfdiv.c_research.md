# Research: sources/bpf-next/arch/parisc/math-emu/sfdiv.c

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/sfdiv.c`
- Purpose: implements single-precision floating-point division using software normalization, non-restoring division, rounding, overflow/underflow classification, and exception signaling.
- Key symbols/deps: exports `sgl_fdiv`; depends on `float.h` and `sgl_float.h`; uses `guardbit`, `stickybit`, `Sgl_denormalize`, `Sgl_setoverflow`, and the trap/flag helpers for invalid, divide-by-zero, overflow, underflow, and inexact.
- Integration/risks/study notes: dispatched for `FDIV`; the core quotient loop subtracts/adds the divisor against a shifted remainder, then converts leftover remainder into guard/sticky state for rounding; the underflow path is intricate because it precomputes whether the rounded result is “tiny,” so that part deserves close review when debugging edge cases.
