# Research: sources/bpf-next/drivers/media/rc/ir-sharp-decoder.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-sharp-decoder.c`
- rc-core raw decoder/encoder for Sharp protocol, including the echoed second half of the transmission.
- `ir_sharp_decode()` measures full symbol period from stored pulse length plus current space, waits for both 15-bit halves, checks the second half as an inverted echo, then emits `RC_PROTO_SHARP`; the encoder emits two 15-bit halves in sequence.
- Depends on `bitrev8()`, rc-core pulse-distance generation, and explicit echo/trailer timing constants.
- Study note: this software decoder sees the full two-half message, whereas `img-ir-sharp.c` intentionally only accepts the first half due to hardware mode limitations.
