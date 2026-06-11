# Research: sources/bpf-next/sound/soc/intel/boards/sof_es8336.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_es8336.c`
- Purpose: SOF machine driver for ES8336/ES8326-class codecs with optional GPIO-controlled speaker/headphone muxing, DMIC, HDMI playback, and HDMI-in capture.
- Important symbols/config: Large `quirk` bitfield encodes SSP port, DMIC enable, jack-detect inversion, GPIO layout, headset mic pin swap, and HDMI-capture SSPs; `sof_es8316_init()` adds route variant for MIC1/MIC2 and headset jack; `sof_8336_trigger()` plus `pcm_pop_work_events()` manage delayed speaker/headphone GPIO switching to reduce pops; `sof_card_dai_links_create()` manually builds codec/DMIC/HDMI/HDMI-in BE links instead of using `sof_board_helpers`.
- Dependencies/integration: Uses ACPI HID fixup to rename codec device, optional software node property injection for `everest,jack-detect-inverted`, ACPI GPIO mapping tables, and `hda_dsp_common` for HDMI controls.
- Risks/study notes: This driver is heavily quirk-driven and mixes DMI, NHLT-derived SSP info, module-param override, and runtime ACPI probing. It stores state in global `quirk`, global `codec_name`, and global `sof_es8336_card`, so probe ordering matters. HDMI BE IDs intentionally shift when DMIC links are absent to match existing topologies.
