# Research: sources/bpf-next/arch/m68k/fpsp040/satanh.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/satanh.S`
- Purpose: software implementation of `fatanh`, plus denormal entry.
- Important symbols: `satanh`, `satanhd`, label `ATANHBIG`.
- Dependencies: external `slognp1`, `t_dz`, `t_operr`, `t_frcinx`, `t_extdnrm`; uses stack to preserve saved FPCR and a synthesized signed `1/2`.
- Integration role: transcendental kernel using `sign(x) * 0.5 * log1p(2|x|/(1-|x|))` on `|x|<1`, divide-by-zero handling on `|x|=1`, and operand error otherwise.
- Risks: exact-boundary behavior depends on `t_dz` vs `t_operr`; reduced argument is written back through `a0` for `slognp1`.
- Study notes: this file is a small, readable example of how transcendental kernels compose through other FPSP kernels instead of duplicating polynomial logic.
