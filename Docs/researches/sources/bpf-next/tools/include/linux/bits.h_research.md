# Research: sources/bpf-next/tools/include/linux/bits.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/linux/bits.h`
- Core bit constant/mask helpers for tools. It defines `BIT_MASK`, `BIT_WORD`, `BITS_PER_BYTE`, and typed `GENMASK*`/`BIT_U*` macros with build-time validation when compiling C.
- Important symbols: `GENMASK_TYPE`, `BIT_TYPE`, and `GENMASK_INPUT_CHECK`. Dependencies are `vdso/bits.h`, UAPI bits, and `linux/build_bug.h`.
- Study note: this header underpins much of the bitfield/bitmap infrastructure above.
