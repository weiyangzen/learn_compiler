# Research: sources/bpf-next/include/linux/byteorder/generic.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/byteorder/generic.h`
Purpose: shared byteorder conversion macro layer mapping arch-provided `__cpu_to_*` primitives to standard kernel names and small helper routines. Important symbols include `cpu_to_{le,be}{16,32,64}`, `hton*`/`ntoh*`, in-place/add-array conversion helpers, and memcpy helpers for endian arrays. Dependencies are architecture `asm/byteorder.h` contracts and typed integer aliases; integration role is the common endian abstraction used across the kernel and ABI-facing code. Risk/study note: most conversions are macros specifically for constant folding, so taking addresses or expecting function semantics is wrong.
