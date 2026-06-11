# Research: sources/bpf-next/drivers/media/platform/allegro-dvt/nal-rbsp.h

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/allegro-dvt/nal-rbsp.h`
- Public header for the RBSP bitstream helper layer.
- `struct nal_rbsp_ops` abstracts read vs write semantics; `struct rbsp` tracks buffer pointer, size, bit position, zero-run state, active ops, and sticky error.
- Integration role: lets H.264/HEVC syntax walkers be written once and reused for both encoding and decoding.
- Study note: this pattern is the key design choice behind the compact codec-specific files.
