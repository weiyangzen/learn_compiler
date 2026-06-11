# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir-jvc.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-jvc.c`
- Declares the JVC hardware-decoder profile plus JVC-specific scancode/filter translation for the ImgTec block.
- `img_ir_jvc_scancode()` requires exactly 16 bits and emits `RC_PROTO_JVC`; `img_ir_jvc_filter()` remaps rc-core scancode bytes into hardware raw-bit ordering.
- Integration is through the exported `img_ir_jvc` `struct img_ir_decoder`, using pulse-distance timing with `unit = 527500` ns and fixed 16-bit free-time constraints.
- Study note: this file is pure protocol description/translation; all register programming and interrupt handling live in `img-ir-hw.c`.
