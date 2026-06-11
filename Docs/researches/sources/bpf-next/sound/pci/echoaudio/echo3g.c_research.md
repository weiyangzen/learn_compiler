# Research: sources/bpf-next/sound/pci/echoaudio/echo3g.c

Source group: `group-004243-c7f14ae2ca92`
Grouped report: `Docs/researches/groups/group-004243-c7f14ae2ca92_research.md`

## `sources/bpf-next/sound/pci/echoaudio/echo3g.c`
- Purpose: Echo3G/Gina3G/Layla3G card-specialization entry file.
- Important symbols/config: 3G-family feature macros (`ECHOCARD_HAS_ASIC`, digital mode switch, ADAT, MIDI, phantom power, etc.); firmware trio (`loader_dsp`, `echo3g_dsp`, `3g_asic`); PCI ID table; broad `pcm_hardware_skel`.
- Dependencies/integration: composes `echo3g_dsp.c`, `echoaudio_dsp.c`, `echoaudio_3g.c`, `echoaudio.c`, `midi.c`; external box type further refines runtime channel counts.
- Risks/study notes: pipe/bus macros resolve through `chip->px_*`/`bx_*`, so runtime topology depends on detected box type rather than fixed constants.
