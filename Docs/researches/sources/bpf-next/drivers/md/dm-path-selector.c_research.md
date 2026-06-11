# Research: sources/bpf-next/drivers/md/dm-path-selector.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-path-selector.c`
- Purpose: registry/loader for path selector modules used by `dm-mpath`.
- Important symbols: internal wrapper `struct ps_internal`, global `_path_selectors` list, `_ps_lock` RW semaphore, `dm_get_path_selector()`, `dm_put_path_selector()`, `dm_register_path_selector()`, `dm_unregister_path_selector()`.
- Dependencies/integration: autoloads selectors with `request_module("dm-%s", name)`; selector lifetime is module-refcounted with `try_module_get()/module_put()`.
- Risks/study notes: straightforward infrastructure code. Key thing to notice is that the public `path_selector_type` is copied into an internal node at registration, so unregister frees the wrapper rather than caller-owned storage.
