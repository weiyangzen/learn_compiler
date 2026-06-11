# Research: sources/bpf-next/drivers/staging/greybus/audio_manager.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/audio_manager.c`
- Purpose: global registry for Greybus audio modules, backed by a `kset`, IDA allocation, and a linked list.
- Important symbols: `gb_audio_manager_add/remove/remove_all()`, `gb_audio_manager_dump_module()`, `manager_kset`, `modules_list`, `module_id`.
- Dependencies/integration: modules are added from `audio_module.c`; per-module sysfs objects are created by `audio_manager_module.c`; optional manager-level sysfs comes from `audio_manager_sysfs.c`.
- Risks: `manager_kset` must exist before external callers use the API. `gb_audio_manager_remove_all()` computes `is_empty` after it has already deleted every list entry, so the warning path is effectively dead.
- Study notes: list membership is protected by `modules_rwsem`, while individual object lifetime is owned by kobject refcounting.
