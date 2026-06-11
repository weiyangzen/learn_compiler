# Research: sources/bpf-next/include/linux/platform_data/mmc-davinci.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mmc-davinci.h`
Purpose: DaVinci MMC board configuration. Key symbols: `struct davinci_mmc_config` with CD/RO/power callbacks, bus width, max freq, capabilities, SG segment count, plus `davinci_setup_mmc()` and controller-version enum. Depends on `mmc/host.h`; integration role is old-style board registration of slot capabilities and power hooks. Risks/study: comments note `get_cd()/get_wp()` may sleep; `wires==0` meaning 4-bit is a non-obvious default.
