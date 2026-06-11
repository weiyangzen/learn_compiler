# Research: sources/bpf-next/sound/drivers/opl3/opl3_seq.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl3/opl3_seq.c`
Purpose: ALSA sequencer-facing wrapper for the OPL3 FM synth.

Key symbols/config: module param `use_internal_drums`; lifecycle helpers `snd_opl3_synth_{use_inc,use_dec,setup,cleanup}`; port subscription callbacks `snd_opl3_synth_use/unuse`; exported MIDI op table `opl3_ops`; sequencer device probe/remove in `opl3_seq_driver`.

Dependencies: ALSA sequencer kernel-client APIs, hwdep mutual exclusion (`hwdep->open_mutex`), OPL3 MIDI/drum logic from sibling files.

Integration role: creates a kernel sequencer client/port, resets synth state on subscription, optionally enables internal percussion mode, and routes sequencer events into `snd_midi_process_event()`.

Risks/study notes: `use_internal_drums` is global module state, not per-card; setup/cleanup rely on `hwdep->used` and open mutex rather than separate synth-specific refcounts; this file is the bridge that switches `opl3->synth_mode` between SEQ and SYNTH behaviors.
