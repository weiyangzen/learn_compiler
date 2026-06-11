# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_stream.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_stream.c`
- Purpose: generic parser that converts packed user/UAPI command streams into firmware command structs, including optional extension headers for quirks/features.
- Important symbols: `stream_def_is_supported()`, `pvr_stream_get_data()`, `pvr_stream_process_1()`, `pvr_stream_process_ext_stream()`, `pvr_stream_process()`, `pvr_stream_create_musthave_masks()`.
- Dependencies: `pvr_device` feature/quirk queries, stream definitions from `pvr_stream.h` and extension constants from `pvr_rogue_fwif_stream.h`.
- Integration role: enforces the stream ABI used to submit geometry/fragment/compute/transfer/static-context data to firmware structs, including device-specific extension records.
- Risks: parser trusts stream-definition ordering and destination offsets; malformed alignment/length values return `-EINVAL`; extension handling is strict about must-have quirk bits and unknown header fields.
- Study notes: the first 8 bytes are `main_stream_len` plus mandatory zero padding; extension streams are only parsed if extra bytes remain.
