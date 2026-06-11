# Research: sources/bpf-next/arch/parisc/math-emu/fmpyfadd.c

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/fmpyfadd.c`
- Purpose: implements fused multiply-add for PA-RISC opcode `0x2E`: `dbl_fmpyfadd`, `dbl_fmpynfadd`, `sgl_fmpyfadd`, and `sgl_fmpynfadd`, including exact multiply in extended precision followed by add/subtract, rounding, and exception reporting.
- Key symbols/deps: depends on `float.h`, `sgl_float.h`, and `dbl_float.h`; uses extended-format helpers (`Dblext_*`, `Sglext_*`), status macros (`Is_*trap_enabled`, `Set_*flag`), and fused-op exception codes (`OPC_2E_*`); special handling covers NaNs, infinities, zeros, denormals, magnitude swapping, alignment caps (`DBLEXT_THRESHOLD`, `SGLEXT_THRESHOLD`), and round-to-mode logic.
- Integration/risks/study notes: `fpudispatch.c` calls these directly for major opcode `0x2E`; the file has large duplicated single/double and negate/non-negate bodies plus legacy K&R-style definitions for three functions, so maintenance risk is high; study the multiply stage, `save`-based sign/magnitude flow, and the `round:` block first, because that is where precision and exception behavior converge.
