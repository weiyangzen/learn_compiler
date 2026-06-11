# Research: sources/bpf-next/drivers/media/platform/allegro-dvt/nal-rbsp.c

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/allegro-dvt/nal-rbsp.c`
- Generic bit/Exp-Golomb reader-writer backend used by both H.264 and HEVC helpers.
- `struct rbsp` state is initialized by `rbsp_init()`, then driven through ops tables `write` and `read`; structure walkers in codec-specific files call the generic wrappers `rbsp_bit()`, `rbsp_bits()`, `rbsp_uev()`, `rbsp_sev()`.
- Handles emulation-prevention insertion/removal implicitly using `num_consecutive_zeros`; this is the core bitstream-format logic that keeps generated NAL payloads valid.
- Integration role: codec-agnostic substrate enabling symmetric read/write traversals.
- Risks/study notes:
  - Emulation-prevention bookkeeping is subtle; any off-by-one here corrupts all higher-level NAL encoders.
  - `rbsp_trailing_bits()` always pads to byte alignment; higher layers must size buffers with some slack.
