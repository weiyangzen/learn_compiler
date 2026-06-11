# Research: sources/bpf-next/arch/sh/math-emu/sfp-util.h

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/math-emu/sfp-util.h`
- Purpose: soft-fp support macros adapted from glibc `longlong.h`.
- Important symbols: multiword add/subtract macros, `umul_ppmm`, `udiv_qrnnd`, low/high-part helpers, and a local `abort()` macro that just `return 0`.
- Dependencies/integration: included by the SH math emulator and soft-fp internals.
- Risks/study notes: the `abort()` override is nonstandard and suppresses hard failure paths, which can hide unsupported cases in emulation code.
