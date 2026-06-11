# Research: sources/babeltrace/src/lib/babeltrace2.c

Source group: `group-000022-7a6b2b5baa8b`
Grouped report: `Docs/researches/groups/group-000022-7a6b2b5baa8b_research.md`

## `sources/babeltrace/src/lib/babeltrace2.c`
- Purpose: exposes simple exported version-query functions for the public Babeltrace 2 library.
- Important symbols: `bt_version_get_major/minor/patch`, `bt_version_get_development_stage`, `bt_version_get_vcs_revision_description`, `bt_version_get_name`, `bt_version_get_name_description`, `bt_version_get_extra_name`, `bt_version_get_extra_description`, `bt_version_get_extra_patch_names`.
- Dependencies: generated/common version macros from `common/version.h`.
- Integration role: final public surface consuming the macros produced partly by `gen-version-i.sh`.
- Risks: empty-string macros are normalized to `NULL`, so callers must handle nullability rather than expecting empty strings.
- Study notes: this file is intentionally thin; the interesting behavior is in build-time macro generation, not here.
