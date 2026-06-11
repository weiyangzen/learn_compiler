# Research: sources/bpf-next/sound/drivers/opl4/opl4_local.h

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl4/opl4_local.h`
Purpose: internal register map, struct definitions, and cross-file declarations for the OPL4 driver.

Key symbols/config: register addresses/bit masks for tone, pitch, level, misc, LFO, envelopes, mixer, and status; `OPL4_MAX_VOICES`; core runtime structs `opl4_sound`, `opl4_region`, `opl4_voice`, `snd_opl4`; declarations for mixer/proc/seq/synth/YRW801 helpers.

Dependencies: includes public `sound/opl4.h`; conditionally exposes proc and sequencer pieces.

Integration role: this is the ABI-like hardware description layer used by all OPL4 implementation files.

Risks/study notes: constants must match the hardware manual exactly; the header encodes both register semantics and the static wavetable-synth model, so incorrect field use would silently skew synthesis.
