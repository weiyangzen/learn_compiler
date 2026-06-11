# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir-sharp.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-sharp.c`
- Sharp protocol profile for the ImgTec hardware decoder, using the secondary decoder-without-leader path.
- `img_ir_sharp_scancode()` only accepts the first 15-bit half-frame (`exp=1`, `chk=0`) and drops the echoed second half; `img_ir_sharp_filter()` can only meaningfully constrain the first part when command bits are masked.
- `img_ir_sharp` sets `decoden = 0`, `decodend2 = 1`, and `d1validsel = 1`, with fixed microsecond timings rather than unit-scaled ones.
- Risk/study point: filter semantics are asymmetric because Sharp transmits a two-part message but the hardware-facing filter only matches the first accepted half cleanly.
