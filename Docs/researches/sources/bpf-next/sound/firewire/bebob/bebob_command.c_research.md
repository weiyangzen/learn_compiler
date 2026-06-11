# Research: sources/bpf-next/sound/firewire/bebob/bebob_command.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/bebob/bebob_command.c`
Purpose: implements AV/C audio selector and BridgeCo vendor-extension transactions used to introspect/control plugs and stream format info.

Important symbols/configuration: `avc_audio_{set,get}_selector()`, `avc_bridgeco_get_plug_*()`, and helper fillers for extension commands. Dependencies/integration: all paths send FCP AV/C transactions and interpret BeBoB/BridgeCo-specific payload layouts; stream discovery and clock-source detection depend on these helpers. Risks/study notes: response-length/status checks are hand-coded and repeated; `avc_bridgeco_get_plug_input()` copies only 5 bytes into a 7-byte output buffer, so callers must rely only on the populated subset visible here.
