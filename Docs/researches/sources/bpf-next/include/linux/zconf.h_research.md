# Research: sources/bpf-next/include/linux/zconf.h

Source group: `group-003824-6ed8a4e44876`
Grouped report: `Docs/researches/groups/group-003824-6ed8a4e44876_research.md`

## `sources/bpf-next/include/linux/zconf.h`
- Purpose: compact kernel copy of zlib configuration constants and base typedefs.
- Important symbols: `MAX_MEM_LEVEL`, `MAX_WBITS`, `DEF_WBITS`, and `DEF_MEM_LEVEL` define compression/decompression workspace defaults; `Byte`, `uInt`, `uLong`, and `voidp` provide classic zlib type aliases.
- Integration role: included by `linux/zlib.h` to pin the in-kernel zlib ABI/configuration expectations.
- Risks: changing `MAX_WBITS` or `MAX_MEM_LEVEL` affects memory usage and compression behavior; the comments explicitly note gzip/minigzip compatibility implications.
- Study notes: this file is mostly compatibility scaffolding, not logic. It matters because the kernel zlib wrapper still uses historical zlib naming and sizing conventions.
