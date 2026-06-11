# Research: sources/bpf-next/drivers/media/platform/allegro-dvt/nal-hevc.c

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/allegro-dvt/nal-hevc.c`
- HEVC/H.265 counterpart to `nal-h264.c`; it reads/writes VPS, SPS, PPS, and filler NALs in Annex B RBSP form.
- Major walkers are `nal_hevc_rbsp_profile_tier_level()`, `nal_hevc_rbsp_vps()`, `nal_hevc_rbsp_sps()`, `nal_hevc_rbsp_pps()`, and VUI/HRD helpers.
- Integration role is again software generation/parsing of non-VCL HEVC metadata used by the Allegro encoder output path.
- The implementation intentionally rejects many optional/advanced syntax areas with `rbsp_unsupported()`, keeping the supported subset narrow.
- Risks/study notes:
  - `nal_hevc_read_pps()` parses the NAL header but does not validate the NAL unit type before decoding PPS syntax.
  - Several structures assume minimal sub-layer/HRD cases (`max_num_sub_layers_minus_1 = 0`, fixed array sizes), matching the driver’s needs rather than a full-spec parser.
