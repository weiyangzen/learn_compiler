# Research: sources/bpf-next/drivers/media/rc/ir-nec-decoder.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-nec-decoder.c`
- rc-core raw decoder/encoder for NEC, NECX, and NEC32 protocols with repeat handling.
- `ir_nec_decode()` tracks `is_nec_x` and `necx_repeat`, reconstructs bytes with `bitrev8()`, and delegates variant identification to `ir_nec_bytes_to_scancode()`; `ir_nec_encode()` converts canonical scancodes back to raw NEC bit layout.
- Important dependencies are rc-core raw helpers (`ir_raw_gen_pd()`), shared NEC scancode conversion logic, and protocol-specific timing constants.
- Study note: this file is the software analogue of `img-ir-nec.c`; comparing the two clarifies which variant decisions are protocol semantics versus hardware-translation quirks.
