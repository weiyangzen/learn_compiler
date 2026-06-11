# Research: sources/bpf-next/sound/pci/echoaudio/layla20.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/layla20.c`
- Card-definition unit for Layla20. It enables ASIC, monitor, input gain, output nominal level, external/output clock switching, MIDI, and continuous-rate PCM exposure up to 50 kHz.
- Important symbols/config: `ECHOCARD_HAS_ASIC`, `ECHOCARD_HAS_OUTPUT_CLOCK_SWITCH`, `ECHOCARD_HAS_MIDI`; firmware IDs `FW_LAYLA20_DSP`/`FW_LAYLA20_ASIC`; PCI IDs; PCM rates include `SNDRV_PCM_RATE_CONTINUOUS`.
- Dependencies: includes `layla20_dsp.c`, generic Echo DSP code, `echoaudio.c`, and `midi.c`.
- Integration role: selects the older Layla20-specific DSP/MIDI stack.
- Risks: continuous-rate exposure depends on DSP support, SG limits, and clock-mode rules enforced in the card DSP file.
- Study notes: this is the Echo board in this subset where the MIDI helper is definitely part of the composed translation unit.
