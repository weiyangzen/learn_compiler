# Research: sources/bpf-next/sound/soc/sti/sti_uniperif.c

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/sti/sti_uniperif.c`
- Purpose: STI uniperipheral front-end/platform wrapper that maps DT compatibles to player/reader variants, exposes common TDM helpers, and registers a single CPU DAI plus generic DMAengine PCM.
- Dependencies/integration: consumes `uniperif.h`, dispatches to `uni_player_init()` or `uni_reader_init()`, reads MMIO/IRQ resources, and optionally switches PCM/TDM mode via the `st,tdm-mode` DT property.
- Risks/study notes: `sti_uniperiph_set_tdm_slot()` strictly constrains frame sizes to 8/16/24/32 bytes; `sti_uniperiph_cpu_dai_of()` assumes a matched compatible and dereferences `of_id->data` directly; control creation mutates control template `index/device` per instance, so the storage backing those controls must really be instance-safe.
