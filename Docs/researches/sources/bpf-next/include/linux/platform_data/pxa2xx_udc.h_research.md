# Research: sources/bpf-next/include/linux/platform_data/pxa2xx_udc.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/pxa2xx_udc.h`
Purpose: PXA2xx USB gadget machine-info header. Key symbols: `struct pxa2xx_udc_mach_info`, command IDs `CONNECT`/`DISCONNECT`, GPIO pullup fields, and conditional `pxa27x_clear_otgph()`. Integration role is abstracting host-connect detection and D+ pullup control. Risks/study: comments distinguish sane VBUS-IRQ boards from older weird hardware; wrong pullup polarity breaks enumeration.
