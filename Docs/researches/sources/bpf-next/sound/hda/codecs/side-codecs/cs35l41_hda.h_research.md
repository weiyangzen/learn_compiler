# Research: sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda.h

Source group: `group-004222-f08ba3bfad41`
Grouped report: `Docs/researches/groups/group-004222-f08ba3bfad41_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda.h`
Public interface and core state definition for the CS35L41 HDA side-codec driver. It defines `struct cs35l41_hda`, speaker-position/GPIO-function/control-bus enums, calibration payload structs, default gain constants, and exported probe/remove/ACPI helper prototypes plus the PM ops symbol. Integration role is the ABI between `cs35l41_hda.c` and per-bus transport wrappers; it also fixes field names used by component binding, DSP state, firmware work, calibration, and ACPI parsing. Study note: the struct exposes both runtime policy (`request_fw_load`, `mute_override`, `playback_started`) and hardware topology (`hw_cfg`, `speaker_id`, `amp_name`), so understanding field lifecycle is important when reading the implementation.
