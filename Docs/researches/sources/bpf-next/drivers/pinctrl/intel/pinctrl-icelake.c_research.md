# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-icelake.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-icelake.c`
Purpose: Combined descriptor for Ice Lake-LP and Ice Lake-N PCH GPIO controllers.

Important symbols/configuration: separate register-offset families `ICL_LP_*` and `ICL_N_*`; `icllp_soc_data` includes mux/function tables for SPI/I2C/UART, while `icln_soc_data` only defines pins and communities; communities use explicit GPP tables with mixed GPIO-base policies (`MATCH`, `ZERO`, `NOMAP`). Integration role: ACPI HIDs `INT3455` and `INT34C3` both route through `intel_pinctrl_probe_by_hid`. Dependencies: shared Intel core, especially support for variable-size GPPs and non-mapped groups. Risks/study notes: LP and N variants differ materially in GPIO-base mapping and supported mux functions; any consumer assuming uniform ICL behavior would be wrong. Several pads have overloaded names indicating multifunction wiring, so pin identity here is descriptive, not a guarantee of enabled mux support.
