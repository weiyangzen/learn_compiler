# Research: sources/bpf-next/sound/mips/hal2.h

Source group: `group-004232-b4b54cde4082`
Grouped report: `Docs/researches/groups/group-004232-b4b54cde4082_research.md`

## `sources/bpf-next/sound/mips/hal2.h`
Purpose: register/bitfield header for HAL2 audio hardware and its indirect register protocol.

Important symbols/configuration: status/revision bits (`H2_ISR_*`, `H2_REV_*`), indirect-address encoding (`H2_IAR_*`), DMA port enable/endian bits, codec control register addresses (`H2I_DAC_C1/C2`, `H2I_ADC_C1/C2`), Bresenham clock register addresses, and C structs mapping the memory-mapped control/AES/volume/synth register banks.

Dependencies: included by `hal2.c`; depends only on Linux integer types.

Integration role: defines the entire HAL2 ABI surface used by the driver, including register addresses, field encodings, and MMIO struct layouts.

Risks: this header is effectively hardware specification turned into C macros. Any field error propagates directly into programming sequences in `hal2.c`.

Study notes: use it alongside `hal2_i_*` helpers. The indirect register scheme is central: writes preload `idr0..idr3` then commit through `iar`, while reads iterate read-back indexes.
