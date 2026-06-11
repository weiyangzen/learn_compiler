# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-av-core.h

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-av-core.h`
- Purpose: central A/V decoder header for the CX23418 integrated analog decoder/digitizer; defines input routing enums, per-subdevice state, register map, and public helpers used by audio/VBI/core code.
- Important symbols: `enum cx18_av_video_input` encodes composite/S-Video/component routing via bit-packed values; `enum cx18_av_audio_input` covers serial and analog inputs; `struct cx18_av_state` stores V4L2 subdev/control state plus VBI slicer timing offsets.
- Configuration/ABI surface: large `CXADEC_*` register map plus audio standard constants like `CXADEC_SELECT_AUDIO_STANDARD_*` and preference/detection codes; these numeric definitions are effectively the driver’s hardware contract.
- Dependencies/integration: depends on V4L2 subdev/control APIs and forward-declared `struct cx18`; inline helpers `to_cx18_av_state`/`to_sd` connect generic V4L2 objects back to driver state; function prototypes split responsibilities across `cx18_av-core.c`, `-firmware.c`, `-audio.c`, and `-vbi.c`.
- Risks/study notes: packed input enum values are not plain ordinal IDs, so callers must treat them as register-routing bitfields; VBI line comments explain a nontrivial conversion from slicer-reported line counts to actual field lines, which is easy to misuse elsewhere.
