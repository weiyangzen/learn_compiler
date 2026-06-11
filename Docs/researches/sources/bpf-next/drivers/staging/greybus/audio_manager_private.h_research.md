# Research: sources/bpf-next/drivers/staging/greybus/audio_manager_private.h

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/audio_manager_private.h`
- Purpose: internal manager-only declarations.
- Important symbols: `gb_audio_manager_module_create()`, `gb_audio_manager_module_dump()`, optional `gb_audio_manager_sysfs_init()`.
- Dependencies/integration: shared between manager core, module object implementation, and optional sysfs frontend.
- Risks: none in the file itself.
- Study notes: this header cleanly separates private construction/dump helpers from the public API.
