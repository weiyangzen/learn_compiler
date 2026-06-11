# Research: sources/bpf-next/arch/powerpc/include/asm/fsl_lbc.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/fsl_lbc.h`
- Purpose: register map, bitfields, and helper API for the Freescale Local Bus Controller and UPM engine.
- Important symbols: `struct fsl_lbc_bank`, `struct fsl_lbc_regs`, extensive `BR_*`, `OR_*`, `LTESR_*`, `LBCR_*`, `FMR_*`, `FIR_*`, `FCR_*`, `FPAR_*` constants; `struct fsl_upm`; helpers `fsl_upm_start_pattern()` and `fsl_upm_end_pattern()`; `struct fsl_lbc_ctrl`.
- Dependencies/integration: heavy MMIO dependence via `in_be32`, `clrsetbits_be32`, `cpu_relax`; exported discovery functions `fsl_lbc_find()`, `fsl_upm_find()`, `fsl_upm_run_pattern()`, controller singleton `fsl_lbc_ctrl_dev`.
- Risks/study notes: this is effectively a hardware programming manual in C. Busy-waiting in `fsl_upm_end_pattern()` assumes the operation bit clears; failure there would hang.
