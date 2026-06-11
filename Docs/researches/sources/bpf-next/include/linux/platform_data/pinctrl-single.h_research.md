# Research: sources/bpf-next/include/linux/platform_data/pinctrl-single.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/pinctrl-single.h`
Purpose: tiny platform-data shim for pinctrl-single legacy wake IRQ handling. Key symbol: `struct pcs_pdata { irq, rearm }`. Integration role is supplying optional wake interrupt and SoC-specific rearm callback, mostly for non-DT legacy OMAP dependencies. Risks/study: header comment explicitly says DT should provide this elsewhere.
