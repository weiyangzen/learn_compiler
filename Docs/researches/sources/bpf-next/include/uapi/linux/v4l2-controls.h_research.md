# Research: sources/bpf-next/include/uapi/linux/v4l2-controls.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/v4l2-controls.h`
Purpose: the central V4L2 control-ID and control-payload UAPI, spanning classic user controls, codec controls, camera controls, radio/flash/JPEG controls, stateless codec decode controls, and HDR/colorimetry metadata.

- Important symbols: control-class bases (`V4L2_CTRL_CLASS_*`), dense control-ID namespaces (`V4L2_CID_*`), many enums for discrete control values, and large stateless decode payload structs such as `v4l2_ctrl_h264_*`, `v4l2_ctrl_hevc_*`, `v4l2_ctrl_vp8_frame`, `v4l2_ctrl_vp9_*`, `v4l2_ctrl_av1_*`, plus HDR structs `v4l2_ctrl_hdr10_cll_info` and `v4l2_ctrl_hdr10_mastering_display`.
- Dependencies: `linux/const.h`, `linux/types.h`; macros like `_BITUL`, `GENMASK`, and many comments assume surrounding V4L2/video UAPI context.
- Integration role: this is the identifier and payload vocabulary that userspace and drivers share for `VIDIOC_{G,S,TRY}_CTRL(S)`-style control exchange, including modern stateless hardware-decoder setup.
- Risks: this is heavily ABI-sensitive. Many structs have reserved fields that must be zeroed. Some controls are deprecated but kept for compatibility. Several payloads are dynamic-array or timestamp-indexed protocols, so callers must follow the exact control-specific contract. Old aliases are preserved, including typo compatibility names.
- Study notes: the file naturally breaks into domains:
  - Classic/user and camera controls: brightness, exposure, focus, white balance, flash, tuner, etc.
  - Stateful codec controls: bitrate/profile/GOP/QP-style knobs.
  - Stateless decode controls: parsed bitstream metadata for H.264, MPEG-2, HEVC, VP8, VP9, AV1, FWHT.
  - Colorimetry/HDR metadata: HDR10 CLL and mastering display descriptors.
  Focus study on struct layouts and flag semantics, because those are the hard ABI surfaces.
