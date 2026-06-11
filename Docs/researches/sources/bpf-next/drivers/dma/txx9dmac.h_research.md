# Research: sources/bpf-next/drivers/dma/txx9dmac.h

Source group: `group-001275-afb38b3ceb91`
Grouped report: `Docs/researches/groups/group-001275-afb38b3ceb91_research.md`

## `sources/bpf-next/drivers/dma/txx9dmac.h`
Header defining TXx9 DMAC register layout, bitfields, core driver structs, and compile-time abstraction over SoC/endianness/simple-chain differences.

- Purpose: central ABI/header for `txx9dmac.c`, including MMIO struct layouts for 32-bit vs 64-bit register files and descriptor formats.
- Important symbols/configuration: `struct txx9dmac_cregs`, `struct txx9dmac_regs`, `struct txx9dmac_desc`, `struct txx9dmac_chan`, `struct txx9dmac_dev`; bit macros for `MCR`, `CCR`, and `CSR`.
- Compile-time behavior: `CONFIG_MACH_TX49XX` enables `txx9_dma_have_SMPCHN()` and `TXX9_DMA_USE_SIMPLE_CHAIN`; endianness selects `CCR_LE`/`MCR_LE` and padding order via `TXX9_DMA_REG32(name)`.
- Descriptor abstraction: in simple-chain mode the hardware descriptor is reduced to `CHAR/SAR/DAR/CNTR`; otherwise the full channel-register layout becomes the descriptor layout and helpers mutate per-descriptor `SAIR/DAIR/CCR/INTENT`.
- Integration role: helper inlines such as `txx9dmac_desc_set_nosimple()`, `txx9dmac_chan_set_INTENT()`, and `is_dmac64()` let the C file avoid scattering preprocessor conditionals.
- Risks: structure layout is part of the hardware-facing ABI, so endianness/padding macros are critical; the meaning of `INTENT` and whether interrupts are per-channel or per-descriptor depends on build target, which can change runtime semantics without touching the `.c` file.
- Study notes: this header is the key to interpreting register accessor code and descriptor preparation in `txx9dmac.c`; read it before tracing transfer setup.
