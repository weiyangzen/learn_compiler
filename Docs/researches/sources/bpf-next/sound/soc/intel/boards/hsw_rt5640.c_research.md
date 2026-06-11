# Research: sources/bpf-next/sound/soc/intel/boards/hsw_rt5640.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/hsw_rt5640.c`
- Purpose: Haswell/Lynx Point machine driver for RT5640, using FE DPCM links plus a single SSP0 codec BE.
- Important symbols/config: `codec_link_hw_params_fixup()` constrains BE params to 48 kHz stereo 16-bit; `codec_link_hw_params()` sets codec sysclk to fixed 12.288 MHz MCLK and updates codec register `0x83` for filter/clock config; `card_dai_links[]` defines System/Offload/Loopback FEs and one I2S/CBC_CFC codec BE.
- Dependencies/integration: Uses `snd_soc_fixup_dai_links_platform_name()` against ACPI platform data and the RT5640 codec header. Card is fully routed via simple DAPM widgets/routes.
- Risks/study notes: Register write `snd_soc_component_update_bits(..., 0x83, ...)` is codec-specific and opaque without the codec driver. Probe mutates the global `hsw_rt5640_card` platform binding. The file ends `module_platform_driver(hsw_rt5640_driver)` without a visible semicolon in the excerpt, which is worth checking in real source formatting.
