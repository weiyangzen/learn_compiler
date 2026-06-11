# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir-sony.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-sony.c`
- Sony SIRC hardware-decoder profile, supporting Sony12/Sony15/Sony20 variants on the ImgTec engine.
- `img_ir_sony_scancode()` chooses protocol by bit length and currently enabled protocol mask; `img_ir_sony_filter()` either honors an exact protocol request or guesses from populated device/subdevice bits, with special handling for overlapping hardware mask fields.
- The exported decoder uses pulse-length mode with `unit = 600000` ns and a free-time range spanning 12 to 20 bits.
- Risk/study point: the filter path exposes a hardware limitation directly: some high device bits and subdevice bits alias, so masks are logically merged for Sony12.
