# Research: sources/bpf-next/arch/m68k/fpsp040/sint.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/sint.S`
- Purpose: implements `fint`, `fintrz`, internal helper `sintdo`, and denormal entry `sintd`.
- Important symbols: `sint`, `sintrz`, `sintdo`, `sintd`, shared worker `sintexc`.
- Dependencies: external `dnrm_lp`, `nrm_set`, `round`, `t_inx2`, `ld_pone`, `ld_mone`, `ld_pzero`, `ld_mzero`, `snzrinx`.
- Integration role: integer-rounding kernel used both for emulated instructions and by decimal-conversion support (`bindec` path via `sintdo`).
- Risks: result mode is encoded into `L_SCR1`; range checks rely on unbiased-exponent thresholds `0x403e` and `0x3ffd`; denormal cases are fully special-cased and must match IEEE directed-rounding semantics exactly.
- Study notes: the main algorithm is “unnormalize to 2^63 scale, round, then renormalize,” which explains the call sequence `dnrm_lp -> round -> nrm_set`.
