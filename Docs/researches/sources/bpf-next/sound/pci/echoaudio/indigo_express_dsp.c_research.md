# Research: sources/bpf-next/sound/pci/echoaudio/indigo_express_dsp.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/indigo_express_dsp.c`
- Shared helper block for Indigo Express-era variants (`DJx`, `IOx`). It adds 64 kHz support and uses `INDIGO_EXPRESS_*` clock encodings instead of `MIA_*`.
- Important symbols: `set_sample_rate()`, `set_vmixer_gain()`, `update_vmixer_level()`, `detect_input_clocks()`, `load_asic()` no-op.
- Dependencies: generic Echo DSP handshake/vector flow and Indigo Express constants from `echoaudio_dsp.h`.
- Integration role: textually included after a tiny card-local file, providing the substantial DSP implementation for x-suffixed Indigo cards.
- Risks: unlike `indigoio_dsp.c`, this sample-rate path does not write `comm_page->sample_rate`; only control-register state and `chip->sample_rate` are updated. If other code depends on the comm-page mirror, behavior could diverge.
- Study notes: useful example of code reuse by inclusion within this driver family.
