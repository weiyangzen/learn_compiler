# Research: sources/bpf-next/drivers/media/platform/imagination/e5010-core-regs.h

Source group: `group-002185-a4de3cbe201c`
Grouped report: `Docs/researches/groups/group-002185-a4de3cbe201c_research.md`

## `sources/bpf-next/drivers/media/platform/imagination/e5010-core-regs.h`
- Register map and bitfield definitions for the E5010/Jasper core block.
- Key symbols: offsets for ID/revision/interrupt/clock/reset/control/status, input/output addressing and strides, image size, quantization tables, CRC registers, and `JASPER_CORE_BYTE_SIZE`.
- Dependencies: used by `e5010-jpeg-enc-hw.*`.
- Integration role: hardware ABI definition for MMIO programming; every encode operation and interrupt ack in the driver depends on these constants.
- Visible risks: dense macro file with many repeated patterns; a single bad mask/shift would silently corrupt programming, so this header is high-value for register-level review.
- Study notes: the driver writes quantization tables as packed 4-byte words across sequential `JASPER_*_QUANTIZATION_TABLE*` offsets.
