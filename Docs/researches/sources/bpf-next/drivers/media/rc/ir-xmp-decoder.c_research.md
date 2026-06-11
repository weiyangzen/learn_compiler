# Research: sources/bpf-next/drivers/media/rc/ir-xmp-decoder.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-xmp-decoder.c`
- Raw decoder for XMP protocol; there is decode support only, no encoder.
- `ir_xmp_decode()` collects 16 nibble-duration fields separated by leader pulses, derives a divider from the known “15” nibble, checks both half-frame checksums, reconstructs address/subaddress/OBC bytes, and treats nonzero toggle as repeat.
- Depends on rc-core raw handler registration and `bitrev.h`, though reconstruction here is nibble-based rather than simple bit reversal.
- Study note: this decoder is duration-normalization heavy; it tolerates sender drift by deriving symbol scale from the message itself instead of hard-coding exact nibble widths.
