# Research: sources/bpf-next/drivers/media/rc/ir-sanyo-decoder.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-sanyo-decoder.c`
- rc-core raw decoder/encoder for the 42-bit Sanyo protocol, reusing NEC-like timing.
- `ir_sanyo_decode()` recognizes a very long repeat space, validates command/inverse-command bytes, reconstructs the 13-bit address with bit reversal, and emits `RC_PROTO_SANYO`; `ir_sanyo_encode()` builds the raw 42-bit frame layout.
- Depends on `bitrev8/16`, rc-core pulse-distance helpers, and fixed timing constants that intentionally mirror NEC.
- Study note: address inverse validation is not rechecked in the raw decoder; it trusts the address packing enough to only verify command bytes explicitly.
