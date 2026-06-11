# Research: sources/bpf-next/sound/pci/emu10k1/emu10k1_synth.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/emu10k1/emu10k1_synth.c`
- ALSA sequencer-device glue for the EMU10K1 WaveTable synth.
- Important symbols: `snd_emu10k1_synth_probe()`, `snd_emu10k1_synth_remove()`, `emu10k1_synth_driver`.
- Dependencies: `snd_emux` core, local operator setup from `snd_emu10k1_ops_setup()`, and chip memory header / voice allocator exported by the main EMU code.
- Integration role: instantiates `snd_emux`, attaches EMU-specific operators, registers the synth with ALSA sequencer, and exposes it as a `module_snd_seq_driver`.
- Risks: probe silently does nothing when `seq_ports <= 0`, so missing synth functionality can be configuration-driven rather than a hard error.
- Study notes: this file is thin; most real synth behavior lives in `emu10k1_callback.c` and `emu10k1_patch.c`.
