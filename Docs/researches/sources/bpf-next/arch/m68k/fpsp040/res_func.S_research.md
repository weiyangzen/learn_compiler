# Research: sources/bpf-next/arch/m68k/fpsp040/res_func.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/res_func.S`
- Purpose: completion path for unsupported-data traps. It normalizes denormal operands, decides whether the 68040 can retry the instruction, handles CU-only cases in software, and performs move-out/packed conversions.
- Important symbols: `res_func`, `cu_norm`, `cu_dnrm`, `ck_wrap`, `frcfpn`, `wr_etemp`, `mv_out`, integer converters `li/wi/bi`, floating move-out paths `xp/sgp/dp`, packed-output path `pack_out`/`p_move`.
- Dependencies: external helpers `mem_write`, `bindec`, `get_fline`, `round`, `denorm`, `dest_ext/dest_dbl/dest_sgl`, `unf_sub`, `nrm_set`, `dnrm_lp`, `ovf_res`, `reg_dest`, `t_ovfl`, `t_unfl`.
- Integration role: this is the “retry or finish in software” engine for unsupported operands. It can either rewrite the frame so the FPU re-executes with normalized data or fully compute/store results.
- Risks: extremely branchy control flow with many instruction-specific fast paths; `DNRM_FLG`/`DY_MO_FLG` encode state compactly and drive wraparound logic for dyadic ops; move-out integer bounds are hand-coded and precision-sensitive.
- Study notes: the `ck_wrap` block is the most architecture-specific part, handling exponent-wrap cases where hardware retry is impossible or wrong.
