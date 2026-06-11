# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_regs.h

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_regs.h`
Register and bitfield definition header for Cedrus MPEG/H264/H265/VP8 engines plus common output/format registers. It is effectively the hardware programming ABI for the driver, with many `SHIFT_AND_MASK_BITS` helpers and address-encoding macros that capture bus-specific register packing. Study note: a large share of correctness across codec files depends on these macros matching silicon quirks exactly.
