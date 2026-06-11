# Research: sources/bpf-next/scripts/dtc/flattree.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/flattree.c`
- Purpose: converts between dtc’s live tree representation and flattened DTB/ASM forms.
- Important symbols/config: `version_table[]` maps DTB version to header size/feature flags; `struct emitter` abstracts binary vs assembly output; `flatten_tree()` serializes nodes/properties, while `unflatten_tree()` reconstructs them from structure/string blocks.
- Dependencies/integration: uses `data_*` utilities, dtc tree structures, `srcfile_relative_open()`, and FDT layout definitions; `dt_to_blob()`, `dt_to_asm()`, and `dt_from_blob()` are key integration points for the dtc CLI.
- Risks: version-specific quirks are substantial: fullpath names, synthetic `name` properties, old alignment rules, and NOP handling all vary; malformed blobs trigger hard `die()` exits.
- Study notes: blob generation honors global padding/reserve options; parsing sets `DTSF_PLUGIN` if `__fixups__` or `__local_fixups__` nodes are present.
