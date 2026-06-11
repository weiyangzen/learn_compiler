# Research: sources/bpf-next/drivers/media/rc/ir-sony-decoder.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-sony-decoder.c`
- rc-core raw decoder/encoder for Sony SIRC 12/15/20-bit protocols.
- `ir_sony_decode()` distinguishes variants by final bit count, reverses payload bit order into canonical `device/subdevice/function`, and gates emission on `enabled_protocols`; encoding uses `ir_raw_gen_pl()`.
- Important dependencies are rc-core pulse-length helpers and the shared Sony timing constants.
- Study note: trailer handling is permissive: after each bit space it can either continue another bit or fall into `STATE_FINISHED` once the remaining space is long enough.
