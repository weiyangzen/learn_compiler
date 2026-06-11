# Research: sources/bpf-next/drivers/input/vivaldi-fmap.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/vivaldi-fmap.c`
- Purpose: tiny helper module for exposing ChromeOS Vivaldi keyboard function-row physical mappings via sysfs formatting.
- Important symbols: `vivaldi_function_row_physmap_show()` iterates `data->function_row_physmap` and emits space-separated 2-digit hex values.
- Dependencies: `struct vivaldi_data` from `linux/input/vivaldi-fmap.h` and `sysfs_emit_at()`.
- Integration role: exported helper for other keyboard/input drivers to reuse rather than duplicating sysfs formatting logic.
- Risks/study notes: no validation beyond `num_function_row_keys`; this is a formatting helper, not a parser or policy owner.
