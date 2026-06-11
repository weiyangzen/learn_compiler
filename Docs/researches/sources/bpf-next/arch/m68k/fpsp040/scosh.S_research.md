# Research: sources/bpf-next/arch/m68k/fpsp040/scosh.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/scosh.S`
- Purpose: software implementation of `fcosh`.
- Important symbols: `scosh`, `scoshd`, constants `T1`, `T2`, `TWO16380`, labels `COSHBIG`, `COSHHUGE`.
- Dependencies: external `setox`, `t_ovfl`, `t_frcinx`; uses saved FPCR in `d1`.
- Integration role: transcendental kernel with three regimes: normal `0.5*(exp(|x|)+exp(-|x|))`, near-overflow scaled-exp reconstruction, and definite-overflow forcing.
- Risks: large-argument path modifies source sign in memory before tail-calling `t_ovfl`; exact cutoff constants are magic and correctness depends on them matching the commentary.
- Study notes: the split around `16380 log2` vs `16480 log2` is specifically to avoid premature overflow while still returning a mathematically correct huge `cosh`.
