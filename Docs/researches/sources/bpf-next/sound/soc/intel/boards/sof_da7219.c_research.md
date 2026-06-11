# Research: sources/bpf-next/sound/soc/intel/boards/sof_da7219.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_da7219.c`
- Purpose: SOF machine driver for Dialog DA7219 headset codec with optional Maxim speaker amplifiers.
- Important symbols/config: Driver-private low bits encode GLK/CML/JSL/MCLK quirks; `platform_clock_control()` toggles codec PLL in DAPM unless `pll_bypass`; `da7219_codec_init()` reads MCLK from topology, optionally enables PLL bypass for 12.288/24.576 MHz MCLK, then wires headset/lineout jack handling; `audio_probe()` rewrites link ordering and card names for legacy compatibility based on board flags and amp type.
- Dependencies/integration: Builds on `sof_board_helpers`, `sof_maxim_common`, and DA7219 codec APIs. Uses `card_late_probe()` to disable MAX98373 speaker pins after boot and to build HDMI controls.
- Risks/study notes: Quirk bit 3 (`SOF_DA7219_MCLK_EN`) changes codec clock model materially. Multiple compatibility card names are synthesized at probe, so userspace-visible card naming depends on detected amp type. `pll_bypass` state influences later DAPM clock events.
