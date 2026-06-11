# Research: sources/bpf-next/include/linux/platform_data/max3421-hcd.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/max3421-hcd.h`
Purpose: MAX3421E USB host controller auxiliary GPIO mapping. Key symbols: `struct max3421_hcd_platform_data { vbus_gpout, vbus_active_level }`. Integration role is telling the HCD which GP output drives VBUS. Risks/study: value `0` means “unused”, so pin numbering semantics matter.
