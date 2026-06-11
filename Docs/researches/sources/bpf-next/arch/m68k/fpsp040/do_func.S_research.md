# Research: sources/bpf-next/arch/m68k/fpsp040/do_func.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/do_func.S`
- Purpose: central dispatcher for unimplemented FP operations on 68040 FPSP. It decodes `CMDREG1B`/`STAG`, special-cases `fmovecr`, and jumps into emulation or forced-result helpers.
- Important symbols: `do_func`, `serror`, forced constants (`PONE`, `PZERO`, `PINF`, `QNAN`, `PPIBY2`), helper loaders `ld_*`, special wrappers `sslogn*`, `sslog2*`, `sslog10*`, `sslognp1`, and dyadic dispatchers `pmod`, `prem`, `pscale`.
- Dependencies: relies heavily on `fpsp.h` frame layout and external handlers such as `t_dz2`, `t_operr`, `t_inx2`, `t_resdnrm`, `src_nan`, `dst_nan`, `sto_cos`, plus algorithm bodies like `slogn`, `smod`, `srem`, `sscale`, `smovcr`.
- Integration role: this is the boundary between trap-time operand classification and actual math kernels. It also normalizes architected behavior for zero/inf/NaN cases before calling slower algorithm code.
- Risks: dense tag/opcode table logic and manual FPSR/FPCR manipulation are easy to break; quotient-byte handling for `fmod`/`frem` depends on sign-bit conventions in temporary frame slots; illegal-extension detection is narrow and table-index math must stay aligned with `tblpre`.
- Study notes: read this with `tbldo/tblpre` semantics in mind; the `pmod`/`prem`/`pscale` mini-dispatch tables show the operand-class matrix the package implements.
