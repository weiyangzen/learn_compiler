# Research: sources/bpf-next/sound/synth/emux/emux_nrpn.c

Source group: `group-004402-36212453e28e`
Grouped report: `Docs/researches/groups/group-004402-36212453e28e_research.md`

## `sources/bpf-next/sound/synth/emux/emux_nrpn.c`
- Purpose/integration: converts MIDI NRPN, GS, XG, and selected sysex controls into EMUX effect updates on ports/channels.
- Important symbols/deps: `send_converted_effect()` is the generic mapper; `awe_effects[]`, `gs_effects[]`, and `xg_effects[]` define control-to-effect translation; exported callbacks are `snd_emux_nrpn()`, `snd_emux_xg_control()`, and `snd_emux_sysex()`.
- Risks/study notes: this layer is translation-only and silently ignores unsupported controls; it depends on `snd_emux_send_effect()` being available/meaningful, so its practical value tracks whether raw effect support is compiled in and consumed by the backend.
