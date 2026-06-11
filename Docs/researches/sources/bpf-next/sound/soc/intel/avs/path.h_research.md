# Research: sources/bpf-next/sound/soc/intel/avs/path.h

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/path.h`
- Purpose: declares runtime path graph objects and exported path/peakvol operations.
- Important symbols: `struct avs_path`, `avs_path_pipeline`, `avs_path_module`, `avs_path_binding`; path state and conditional-path linkage fields.
- Dependencies: pulls in `avs.h` and topology definitions; uses ALSA hw-constraint and mixer-control types in function prototypes.
- Integration role: shared runtime model used by PCM code and path-management implementation.
- Risks/study notes: `state` is tracked at path granularity even though operations iterate per-pipeline; conditional path ownership is represented through linked lists in both source and sink directions, so lifecycle ordering matters.
