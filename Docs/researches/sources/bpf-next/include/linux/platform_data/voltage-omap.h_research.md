# Research: sources/bpf-next/include/linux/platform_data/voltage-omap.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/voltage-omap.h`
Purpose: OMAP voltage-domain metadata and lookup helpers. Key symbols: `struct omap_volt_data` with nominal voltage and SmartReflex/VP tuning values, `voltdm_lookup()`, `voltdm_get_voltage()`, `omap_voltage_get_voltdata()`. Integration role is exposing voltage-domain tables and lookup APIs to OMAP PM code. Risks/study: comments tie values to OPP-specific error-min/gain parameters, so data correctness affects DVFS stability.
