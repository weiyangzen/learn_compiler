# Research: sources/bpf-next/include/linux/platform_data/ti-sysc.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/ti-sysc.h`
Purpose: major TI sysc platform-data/capabilities schema for interconnect target modules. Key symbols: module-type enum, `ti_sysc_cookie`, `sysc_regbits`, many quirk bits, `sysc_capabilities`, `sysc_config`, `ti_sysc_module_data`, `ti_sysc_platform_data`. Integration role is translating DT/module data into hwmod-like reset/idle/clockdomain operations. Risks/study: this header encodes a large hardware-quirk taxonomy; several fields are signed offsets where `-ENODEV` can mean “absent,” which is unusual and worth tracking.
