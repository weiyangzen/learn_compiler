# Research: sources/bpf-next/sound/isa/gus/gusmax.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gusmax.c`
- Frontend for GUS MAX, pairing GF1 synth hardware with a WSS codec on a shared IRQ/DMA arrangement.
- `struct snd_gusmax` tracks both subdevices plus status-register addresses; a custom IRQ handler polls GF1 and WSS interrupt sources and dispatches both.
- `snd_gusmax_init()` programs the board routing latch (`MAXCNTRLPORT`) based on GF1 port and DMA widths, then shared init proceeds through `snd_gus_initialize()`, `snd_wss_create/pcm/mixer/timer`, optional GF1 PCM, and rawmidi.
- Mixer controls are renamed to map WSS AUXA/AUXB onto Synth/CD semantics, matching board wiring.
- Risks/study notes: IRQ is requested only once at the wrapper level even though GF1 was created with a negative IRQ; PM resume must restore the board latch before resuming codec and GF1.
