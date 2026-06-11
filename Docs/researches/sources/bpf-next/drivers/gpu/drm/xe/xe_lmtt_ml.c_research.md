# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt_ml.c

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt_ml.c`
- Purpose: defines the multi-level LMTT format for newer hardware with 48-bit host/guest LMEM addressing.
- Key symbols: `lmtt_ml_*` helpers and exported `lmtt_ml_ops`; introduces a root L3, per-VF L2, and 2 MiB leaf PTEs.
- Dependencies/configuration: similar bitfield/alignment machinery to the 2-level variant, but with 64-bit PDEs and a 32 GiB second-level stride.
- Integration role: selected by `xe_lmtt_init()` when `GRAPHICS_VERx100(xe) >= 1260`.
- Risks/study notes: all upper-level entries are 64-bit while leaves are 32-bit, so mixed-width table walking is a key detail when reading or extending the code.
