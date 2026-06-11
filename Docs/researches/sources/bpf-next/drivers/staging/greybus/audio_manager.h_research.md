# Research: sources/bpf-next/drivers/staging/greybus/audio_manager.h

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/audio_manager.h`
- Purpose: public API and descriptor definitions for the Greybus audio manager.
- Important symbols: `struct gb_audio_manager_module_descriptor`, `struct gb_audio_manager_module`, exported add/remove/dump APIs.
- Dependencies/integration: used by `audio_module.c` to notify higher layers about connected modules.
- Risks: descriptor name length is fixed at 64 bytes and the external ABI for sysfs/user tooling depends on these fields.
- Study notes: the manager is metadata-oriented; it does not control stream behavior directly.
