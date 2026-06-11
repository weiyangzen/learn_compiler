# Research: sources/bpf-next/sound/pci/echoaudio/indigoio_dsp.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/indigoio_dsp.c`
- Indigo IO-specific DSP hooks for a no-ASIC, internal-clock-only card with monitor and vmixer support.
- Important symbols: `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_vmixer_gain()`, `update_vmixer_level()`.
- Dependencies: generic Echo handshake/vector helpers and `struct comm_page` fields. Unlike other Indigo variants, `set_sample_rate()` only writes `comm_page->sample_rate` and sends `DSP_VC_UPDATE_CLOCKS`.
- Integration role: tailored implementation for the IO firmware protocol.
- Risks: there is no local validation of supported sample rates; enforcement must come from PCM constraints elsewhere. Any mismatch between host-advertised rates and firmware-supported rates would surface late.
- Study notes: this file is simpler than the MIA-style Indigo variants because rate selection is delegated entirely to firmware.
