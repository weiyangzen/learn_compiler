# Research: sources/bpf-next/arch/m68k/fpsp040/srem_mod.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/srem_mod.S`
Implements `smod` and `srem` for 68040 FPSP extended-precision `FMOD`/`FREM`, with explicit normalization of denormal inputs, quotient-sign tracking (`SignX`, `SignY`, `SignQ`), and a shift/subtract remainder loop (`Mod_Loop`, `Rem_is_0`, `Tie_Case`). It depends on `fpsp.h` scratch-frame layout plus `t_avoid_unsupp`; integration-wise it writes the quotient low 7 bits into `FPSR` and may rescale tiny results via `Scale`, so study the bias adjustments around `Get_Mod`/`Do_Scale` and the REM tie-to-even path, which are the highest-risk correctness areas.
