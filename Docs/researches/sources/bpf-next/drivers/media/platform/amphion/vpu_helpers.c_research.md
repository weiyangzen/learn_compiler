# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_helpers.c

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_helpers.c`
- Purpose: common utility layer for format discovery, dimension clamping, plane-size calculation, circular stream-buffer access, volatile controls, start-code scanning, ID-name mapping, and codec profile/level translation.
- Important symbols/config: sibling-format helpers, `vpu_helper_get_plane_size()`, stream-buffer copy/memset/free-space helpers, `vpu_helper_find_startcode()`, `vpu_id_name()`, `vpu_codec_state_name()`, H.264/HEVC profile/level mappers.
- Dependencies/integration: widely used by encoder, decoder, debugfs, and Malone RPC backend.
- Risks/study notes: `vpu_helper_read_byte()` indexes by `pos % length` rather than `(pos - phys)`, so callers assume compatible address ranges; only H.264 start-code stripping is implemented here; `find_in_array_u8` returns `0` on miss, which is also a valid mapped index in some tables.
