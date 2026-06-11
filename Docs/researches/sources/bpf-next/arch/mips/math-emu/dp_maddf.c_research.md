# Research: sources/bpf-next/arch/mips/math-emu/dp_maddf.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_maddf.c`
Purpose: fused multiply-add/subtract family for doubles, backing both classic and 2008-style ops. `_dp_maddf()` handles NaN/infinity/zero corner cases, performs a 128-bit product, aligns/adds with the addend, then rounds via `ieee754dp_format()`; wrappers expose `maddf`, `msubf`, `madd`, `msub`, `nmadd`, `nmsub`. Risk: this is numerically and bit-width complex, so it is a prime area for subtle regressions.
