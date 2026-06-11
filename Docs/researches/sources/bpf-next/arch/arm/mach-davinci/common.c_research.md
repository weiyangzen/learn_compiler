# Research: sources/bpf-next/arch/arm/mach-davinci/common.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/common.c`
- Purpose and role: common early SoC initialization for DaVinci, including JTAG ID-based CPU detection and late cpufreq init.
- Key symbols/config: global `davinci_soc_info`, `davinci_init_id()`, `davinci_common_init()`, `davinci_init_late()`.
- Dependencies, risks, study notes: early ID read requires IO mapping and explicit TLB/cache flushes before calling `davinci_init_id()`. This file underpins `cpu_is_*` style runtime detection via populated `davinci_soc_info`.
