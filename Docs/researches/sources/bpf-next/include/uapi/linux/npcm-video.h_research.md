# Research: sources/bpf-next/include/uapi/linux/npcm-video.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/npcm-video.h`
Purpose: small V4L2 UAPI for the NPCM video capture/differentiation engine. Key ABI is `V4L2_CID_NPCM_CAPTURE_MODE`, `enum v4l2_npcm_capture_mode`, and `V4L2_CID_NPCM_RECT_COUNT`; it depends on `<linux/v4l2-controls.h>` and integrates as driver-private controls layered on the V4L2 control ID space. Risks/study: userspace must match control semantics to mode (`COMPLETE` vs `DIFF`), and the header intentionally omits behavior details in favor of external documentation.
