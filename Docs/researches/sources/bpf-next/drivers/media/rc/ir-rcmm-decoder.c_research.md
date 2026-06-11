# Research: sources/bpf-next/drivers/media/rc/ir-rcmm-decoder.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-rcmm-decoder.c`
- Raw decoder/encoder for Philips RCMM 32/24/12-bit protocols using 2-bit symbols encoded by space length.
- `ir_rcmm_decode()` builds 2 bits per symbol, can early-complete 12/24-bit frames through `rcmm_miscmode()`, and treats the 32-bit mode bitfield as optionally carrying a toggle.
- Depends on rc-core pulse/space helpers, enabled protocol masks, and the small `rcmmspace[]` table used by the encoder.
- Study note: unlike most decoders here, “decode failure” from an impossible symbol can mean “shorter valid frame”, which is why `rcmm_miscmode()` sits on the error path.
