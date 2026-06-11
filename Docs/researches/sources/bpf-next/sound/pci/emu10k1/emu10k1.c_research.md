# Research: sources/bpf-next/sound/pci/emu10k1/emu10k1.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/emu10k1/emu10k1.c`
- PCI driver front-end for EMU10K1/Audigy/Audigy2 family cards. It exposes module parameters, enumerates supported PCI device IDs, probes cards, builds ALSA PCM/mixer/MIDI/FX/timer devices, optionally sets up the sequencer synth, and provides suspend/resume hooks.
- Important symbols: module params (`index`, `id`, `enable`, `extin`, `extout`, `seq_ports`, `max_synth_voices`, `max_buffer_size`, `enable_ir`, `subsystem`), `snd_emu10k1_ids[]`, `snd_card_emu10k1_probe()`, PM callbacks, `emu10k1_driver`.
- Dependencies: `snd_emu10k1_create()` and a long list of subsystem constructors from other EMU files, conditional sequencer support via `ENABLE_SYNTH`, PCI/ALSA core APIs.
- Integration role: top-level entry point that turns chip creation into a full ALSA card with optional synth and P16V support.
- Risks: probe sequencing is long and stateful; any constructor failure aborts card creation. `max_buffer_size` is clamped but interpreted in MB, so misconfiguration can be expensive. Card index handling uses a static `dev` counter.
- Study notes: this file is best read after `emu10k1_main.c`, which implements `snd_emu10k1_create()` and most hardware bring-up.
