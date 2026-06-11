# Research: sources/bpf-next/sound/pci/echoaudio/darla24.c

Source group: `group-004243-c7f14ae2ca92`
Grouped report: `Docs/researches/groups/group-004243-c7f14ae2ca92_research.md`

## `sources/bpf-next/sound/pci/echoaudio/darla24.c`
- Purpose: Darla24 card-specialization entry file for the shared Echoaudio stack.
- Important symbols/config: feature macros add external clock, nominal level, super-interleave; firmware `ea/darla24_dsp.fw`; two subsystem IDs; wider `pcm_hardware_skel` up to 96 kHz and 8 channels.
- Dependencies/integration: same compile-time composition pattern as Darla20, but with `darla24_dsp.c`.
- Risks/study notes: card capabilities are almost entirely macro-controlled here; multi-rate behavior lives in DSP-specific code.
