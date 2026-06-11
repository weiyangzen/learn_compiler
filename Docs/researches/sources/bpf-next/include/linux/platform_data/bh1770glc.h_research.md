# Research: sources/bpf-next/include/linux/platform_data/bh1770glc.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/bh1770glc.h`
Platform-data API for the BH1770GLC/SFH7770 combined sensor driver. It defines LED-current constants, the neutral glass attenuation scale, and `bh1770_platform_data` with optical attenuation and IRQ resource callbacks. Like `apds990x.h`, the dominant risk is board calibration: `glass_attenuation` influences lux/proximity interpretation and depends on the enclosure.
