# Research: sources/bpf-next/arch/arm/mach-pxa/mfp-pxa2xx.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa2xx.c`
Purpose: runtime pinmux/low-power/wakeup implementation for PXA2xx GPIO/MFP state. Key symbols/config: `gpio_desc[]`, `pxa2xx_mfp_config()`, `pxa2xx_mfp_set_lpm()`, `gpio_set_wake()`, family-specific init helpers `pxa25x_mfp_init()` and `pxa27x_mfp_init()`, keypad wake handling, and PM syscore suspend/resume save/restore. Dependencies/integration: programs GAFR/GPDR/PGSR/PWER/PKWR registers from encoded macros in `mfp-pxa25x.h`/`mfp-pxa27x.h`; registered as `postcore_initcall`. Risks/study notes: low-power direction and wake capability are validated dynamically and can warn at runtime; `MFP_LPM_KEEP_OUTPUT` handling modifies suspend state based on live GPIO level, which is subtle and easy to miss.
