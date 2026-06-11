# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt_types.h

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt_types.h`
- Purpose: shared internal types for LMTT implementations.
- Key symbols: `struct xe_lmtt`, `struct xe_lmtt_pt`, `struct xe_lmtt_ops`, `LMTT_PTE_INVALID`.
- Dependencies/configuration: abstracts page-table-tree shape from the hardware-format-specific ops tables.
- Integration role: this is the contract between generic `xe_lmtt.c` logic and the per-format files.
- Risks/study notes: `entries[]` only exists for non-leaf tables, so generic code must keep level accounting correct.
