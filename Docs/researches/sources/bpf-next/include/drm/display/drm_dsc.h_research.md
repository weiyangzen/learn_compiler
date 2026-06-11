# Research: sources/bpf-next/include/drm/display/drm_dsc.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_dsc.h`
- Purpose: core data-model/header definitions for VESA DSC configuration and Picture Parameter Set serialization.
- Important symbols: DSC constants, `drm_dsc_rc_range_parameters`, `drm_dsc_config` (full encoder configuration model), `drm_dsc_picture_parameter_set` (wire-format packed PPS fields), and `drm_dsc_pps_infoframe` (DP SDP header plus PPS payload).
- Dependencies/integration: includes `drm_dp.h` because DSC PPS delivery is embedded in DP SDP framing. Used by DSC computation helpers and DP/HDMI compression programming paths.
- Risks: `drm_dsc_picture_parameter_set` is wire-format ABI with many big-endian multi-byte fields and split-bit encodings. `drm_dsc_config` has many interdependent fields; inconsistent setup can yield invalid PPS packing even if types compile.
- Study notes: separate “semantic config” (`drm_dsc_config`) from “serialized PPS” (`drm_dsc_picture_parameter_set`). The field comments map directly to spec bitfields and are the main value of this header.
