# Research: sources/bpf-next/arch/arm/mach-pxa/mfp-pxa3xx.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa3xx.c`
Purpose: PM syscore glue for the generic PXA3xx MFP framework. Key symbols/config: `pxa3xx_mfp_suspend()` calls `mfp_config_lpm()`, `pxa3xx_mfp_resume()` restores run-time config and clears `ASCR_RDH` while preserving write-1-to-clear DxS bits, `pxa3xx_mfp_syscore` exports these hooks. Dependencies/integration: depends on generic `linux/soc/pxa/mfp.h` runtime plus PXA3xx power-status registers. Risks/study notes: comments acknowledge suspend policy is coarse; it does not distinguish between different low-power states.
