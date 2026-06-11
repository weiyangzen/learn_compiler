# Research: sources/bpf-next/arch/m68k/fpsp040/scale.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/scale.S`
- Purpose: emulates `fscale`, scaling destination exponent by integer-truncated source.
- Important symbols: `sscale`, `SRC_BNDS`, path labels `src_small`, `src_in`, `src_neg`, `fix_dnrm`, `fix_unfl`, `dst_dnrm`, `src_out`.
- Dependencies: external `t_ovfl2`, `t_unfl`, `round`, `t_resdnrm`; depends on `FPTEMP` as destination and `ETEMP` as source.
- Integration role: selected from `do_func`/`pscale` when operand tags admit actual scaling. It handles fast exponent edits for common cases and falls back to shared underflow/overflow helpers for denormal or extreme results.
- Risks: integer conversion of the source uses forced round-to-zero in live FP state; denormal-fix loops manually shift mantissas and set FPSR bits, which is easy to get subtly wrong.
- Study notes: `fscale` is mostly exponent arithmetic, so this file is a good contrast with polynomial transcendental kernels.
