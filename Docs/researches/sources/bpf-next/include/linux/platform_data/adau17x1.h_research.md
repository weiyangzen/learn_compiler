# Research: sources/bpf-next/include/linux/platform_data/adau17x1.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/adau17x1.h`
Platform-data types for ADAU17x1/ADAU1761/ADAU1781 audio codecs. It defines microphone bias voltage, JACKDET/DIGMIC pin mode, jack-detect debounce, output modes, and two board structs (`adau1761_platform_data`, `adau1781_platform_data`) describing analog routing and microphone topology. Risk centers on board-specific pin multiplexing and output mode choices because they affect codec register programming and the physical signal path.
