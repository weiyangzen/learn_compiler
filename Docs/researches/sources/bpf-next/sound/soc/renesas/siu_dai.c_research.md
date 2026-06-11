# Research: sources/bpf-next/sound/soc/renesas/siu_dai.c

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/renesas/siu_dai.c`
- Purpose: SIU DAI/control-side driver: initializes SIU/SPB firmware execution, port format/clocking, and mixer controls for playback/capture volume.
- Important symbols: `siu_flags[]` maps per-port IFCTL bit patterns for I2S/PCM/SPDIF; `siu_dai_spbstart()` loads PRAM/XRAM/YRAM firmware state into MMIO; `siu_dai_set_fmt()` and `siu_dai_set_sysclk()` configure interface mode and parent clocks.
- Dependencies/integration: Depends on firmware file `siu_spb.bin`, global `siu_i2s_data`, and `siu_component` from `siu_pcm.c`; platform driver name is `"siu-pcm-audio"`.
- Control path: `siu_init_port()` allocates `siu_port` and registers playback/capture ALSA mixer controls; `siu_dai_prepare()` starts SPB only once per active port and tracks active directions with `play_cap`.
- Risks/study notes: Firmware data is copied from `request_firmware()` and then mutated in-place for SPB selection; SPDIF support is deliberately disabled despite bit definitions; `siu_i2s_data` being global again limits scalability and makes sequencing between PCM and DAI code important.
