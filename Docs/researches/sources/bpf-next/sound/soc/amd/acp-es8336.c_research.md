# Research: sources/bpf-next/sound/soc/amd/acp-es8336.c

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/amd/acp-es8336.c`
Purpose: machine driver for AMD Stoney/Jadeite-class systems using the ES8336/ES8316 codec with speaker power GPIO control.

- Important symbols: `st_es8336_init()` for jack setup, `st_es8336_codec_startup()` forcing 48 kHz stereo and populating `acp_platform_info`, DAPM speaker-power supply event `sof_es8316_speaker_power_event()`, late ACPI GPIO hookup `st_es8336_late_probe()`, DMI quirk table, and `st_es8336_probe()`.
- Dependencies: ACPI match `"AMDI8336"`, codec device `"ESSX8336"`, GPIO consumer/ACPI GPIO mapping, ACP DMA platform `"acp_audio_dma.0"`, and DMI product detection.
- Integration role: selects the card only on recognized DMI systems, registers routes/widgets/controls, acquires the codec-side `"pa-enable"` GPIO during late probe, and uses startup metadata to map both playback and capture onto `I2S_MICSP_INSTANCE`.
- Risks: card selection is entirely DMI-driven and returns `-ENODEV` otherwise; `codec_dev` and `gpio_pa` are static globals; codec naming mixes ES8336 machine naming with `"ES8316 HiFi"` DAI naming, so variant mapping deserves attention.
- Study notes: this is another thin machine layer; actual audio movement is delegated to ACP platform/DMA code.
