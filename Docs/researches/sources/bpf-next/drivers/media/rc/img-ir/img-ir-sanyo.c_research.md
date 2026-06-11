# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir-sanyo.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-sanyo.c`
- Defines Sanyo support for the ImgTec hardware decoder, reusing NEC-like timings but with 42-bit payload validation.
- `img_ir_sanyo_scancode()` accepts repeat frames with zero length, validates inverted 13-bit address and 8-bit data fields, and emits `RC_PROTO_SANYO`; `img_ir_sanyo_filter()` constructs the 42-bit raw match mask.
- The exported decoder enables repeat mode with NEC-like repeat timings and fixed 42-bit free-time limits.
- Study note: this is a good example of protocol reuse at the timing level but divergence at the frame-layout level.
