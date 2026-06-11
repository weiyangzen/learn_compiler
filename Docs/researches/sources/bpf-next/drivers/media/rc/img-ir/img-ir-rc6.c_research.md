# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir-rc6.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-rc6.c`
- RC-6 hardware-decoder profile for the ImgTec block, limited here to RC6 mode 0 scancodes.
- `img_ir_rc6_scancode()` documents and compensates for header/trailer corruption from the hardware decoder, validates mismatched trailer halves, rejects nonzero modes, and returns `RC_PROTO_RC6_0`; filtering is unsupported.
- `img_ir_rc6` uses biphase mode, active-high input polarity, custom extracted timings instead of nominal protocol timings, and fixed 21-bit free-time bounds.
- Study note: this file is mostly a hardware-workaround layer; the comments explain the on-wire/header mismatch better than any external spec would.
