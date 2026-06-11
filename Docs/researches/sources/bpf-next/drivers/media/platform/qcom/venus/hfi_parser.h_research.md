# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_parser.h

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_parser.h`
- Purpose: declares `hfi_parser()` and provides inline helpers for querying parsed capability ranges from a `venus_inst`.
- Important symbols: `get_cap()`, `cap_min/max/step()`, and convenience wrappers like `frame_width_min()`, `frame_height_max()`, `frate_*()`, `core_num_max()`, `mbs_per_frame_max()`.
- Dependencies: depends on `core.h` and `venus_caps_by_codec()` returning the relevant `hfi_plat_caps`.
- Integration role: central read API used by higher layers such as decoder setup and PM/load code to constrain formats and compute resource requirements.
- Risks and study notes: missing capability entries silently return `0`, so callers must distinguish “unsupported/missing” from valid zero-valued caps; this makes defensive call-site validation important.
