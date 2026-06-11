# Research: sources/bpf-next/drivers/media/platform/allegro-dvt/nal-h264.c

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/allegro-dvt/nal-h264.c`
- Implements H.264 RBSP/NAL read-write helpers for SPS, PPS, and filler NAL units.
- Structure-walking functions such as `nal_h264_rbsp_sps()`, `nal_h264_rbsp_pps()`, and `nal_h264_rbsp_vui_parameters()` are dual-use: the same traversal works for encode and decode through the generic RBSP ops table.
- The writer path prepends Annex B start codes and NAL headers, then emits syntax elements with Exp-Golomb/bitfield helpers from `nal-rbsp`.
- The reader path validates start code and some header fields for SPS/filler parsing; PPS parsing is looser and largely trusts structure order after the start code.
- Integration role: `allegro-core.c` uses these helpers to synthesize parameter/filler NALs because the hardware output needs software-inserted non-VCL units.
- Risks/study notes:
  - Unsupported advanced syntax branches set `rbsp->error = -EINVAL`, so this helper targets a restricted subset rather than a general H.264 parser.
  - The code assumes Annex B framing, not length-prefixed AVC.
  - `nal_h264_read_pps()` skips the NAL header instead of validating the unit type, so malformed input checks are weaker there.
