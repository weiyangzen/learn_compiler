# Research: sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-byteproc.c

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-byteproc.c`
- Purpose: intermediate DCMIPP V4L2 subdev implementing decimation and crop on byte-stream formats between input and capture entities.
- Important symbols: `dcmipp_byteproc_pix_map_list[]` provides bytes-per-pixel for mbus formats. State is held in pad formats plus sink `compose` and source `crop` rectangles. `dcmipp_byteproc_configure_scale_crop()` converts those rectangles into DCMIPP decimation/crop registers.
- Dependencies: V4L2 subdev pad/state APIs, media controller, DCMIPP common helpers/macros.
- Integration role: pipeline transformer between `dcmipp_input` and `dcmipp_bytecap`. It does not change the mbus code, only geometry. `enable_streams` programs hardware then enables the upstream subdev.
- Risks: transform capabilities are intentionally constrained: JPEG/Bayer disable compose, only 1 or 2 BPP formats can decimate, and decimation factors are quantized (`1/2`, `1/4`). Sink/source crop/compose semantics are non-obvious because hardware order is decimation before crop.
- Study notes: pay attention to the swapped pad semantics documented in comments: compose lives on the sink pad, crop on the source pad. That explains the selection handlers and state updates.
