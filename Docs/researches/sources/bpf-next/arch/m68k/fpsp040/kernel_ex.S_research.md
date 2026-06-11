# Research: sources/bpf-next/arch/m68k/fpsp040/kernel_ex.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/kernel_ex.S`
- Purpose: shared exception-result helpers used by math kernels to force architected divide-by-zero, operand error, underflow, overflow, inexact, NaN, and denormal-result behavior.
- Important symbols: `t_dz`, `t_dz2`, `t_operr`, `t_unfl`, `t_ovfl`, `t_ovfl2`, `t_inx2`, `t_frcinx`, `dst_nan`, `src_nan`, `t_extdnrm`, `t_resdnrm`, `t_avoid_unsupp`.
- Dependencies: external helpers `ovf_r_k`, `unf_sub`, `nrm_set`; depends on callers setting `a0` to the exceptional operand and on `d1` often holding the saved user FPCR for NaN return paths.
- Integration role: algorithm files call into these routines instead of open-coding FPSR/FPCR semantics. They centralize store suppression, exceptional operand formation, and underflow/overflow writeback preparation.
- Risks: several helpers rely on implicit caller state (`a0`, `d1`, frame scratch contents); NaN handling mutates source/destination payloads differently depending on trap enables; underflow code must mirror hardware-visible WBTEMP/STICKY behavior.
- Study notes: compare `t_extdnrm` vs `t_resdnrm` for “f(x)=x” denormal flows; they differ mainly in whether inexact/accrued bits are forced.
