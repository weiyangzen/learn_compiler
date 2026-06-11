# Research: sources/bpf-next/include/linux/platform_data/usb-ohci-pxa27x.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/usb-ohci-pxa27x.h`
Purpose: PXA27x OHCI platform data. Key symbols: `struct pxaohci_platform_data` with init/exit, many flag bits for ports/polarity/OC mode, power-on delay, port mode, power budget, and `pxa_set_ohci_info()`. Integration role is configuring root-port power/OC wiring and initialization policy. Risks/study: several flags interact (`POWER_SENSE_LOW`, `POWER_CONTROL_LOW`, `OC_MODE_*`), so polarity errors are easy.
