# Research: sources/babeltrace/src/lib/plugin/plugin.c

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/plugin/plugin.c`
Purpose: implements public plugin discovery APIs across files, directories, standard search paths, built-in plugins, and optional Python provider fallback, plus plugin-set and component-class lookup helpers. Important symbols are `bt_plugin_find_all*()`, `bt_plugin_find()`, directory walk machinery using `nftw`, Python provider initialization, and public getters for plugin metadata/component classes. Dependencies: `plugin-so`, optional Python provider `GModule`, filesystem APIs, pthread mutex around directory walk shared state, and plugin set helpers from `plugin.h`; integration role is the top-level plugin discovery layer exposed to users. Risks/study notes: directory scanning uses global mutable `append_all_from_dir_info`, serialized by mutex but still a central concurrency hotspot; duplicate plugin names are deduplicated at set insertion, which can hide shadowing details.
