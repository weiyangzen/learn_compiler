# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir-nec.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-nec.c`
- Provides the ImgTec hardware profile for NEC-family protocols, including NEC, NECX, and NEC32 decode/filter conversion.
- `img_ir_nec_scancode()` distinguishes variants by inverse-byte checks and uses `bitrev8()` for NEC32’s transmitted bit order; `img_ir_nec_filter()` either honors an exact protocol bit or infers one from the scancode/mask shape.
- Exported `img_ir_nec` enables repeat handling (`repeat = 108`) with alternate repeat timings, so `img-ir-hw.c` can switch into repeat mode after first keydown.
- Risk/study point: filter generation is variant-sensitive; wake filters pass a single protocol bit, while normal filters may guess based on which scancode fields are populated.
