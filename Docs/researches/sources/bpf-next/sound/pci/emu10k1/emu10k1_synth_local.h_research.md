# Research: sources/bpf-next/sound/pci/emu10k1/emu10k1_synth_local.h

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/emu10k1/emu10k1_synth_local.h`
- Local shared header for the EMU10K1 synth submodule.
- Important symbols: prototypes for `snd_emu10k1_sample_new/free()`, `snd_emu10k1_ops_setup()`, `snd_emu10k1_synth_get_voice()`, plus inclusion of `sound/emu10k1_synth.h`.
- Dependencies: ALSA core, EMU synth public header, kernel time header.
- Integration role: ties together the synth callback, patch-loading, and probe code without exposing extra details to the rest of the driver.
- Risks: minimal; mostly declaration-only. The typo in the comment (`defininitons`) is harmless.
- Study notes: use this as the map of synth-private entry points before diving into the implementation files.
