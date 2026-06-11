# Research: sources/bpf-next/include/linux/zutil.h

Source group: `group-003825-38f827e063e7`
Grouped report: `Docs/researches/groups/group-003825-38f827e063e7_research.md`

## `sources/bpf-next/include/linux/zutil.h`
- Purpose: internal zlib support header, not a public API. It defines core constants, utility typedefs, and an inline Adler-32 implementation.
- Important symbols/config:
  Typedefs `uch`, `ush`, `ulg`; block-kind constants `STORED_BLOCK`, `STATIC_TREES`, `DYN_TREES`; match bounds `MIN_MATCH`, `MAX_MATCH`; `PRESET_DICT`; checksum parameters `BASE`, `NMAX`; loop-unroll macros `DO1/2/4/8/16`.
  `zlib_adler32()` updates or initializes an Adler-32 checksum.
- Dependencies: `linux/zlib.h` for zlib types like `uLong`, `Byte`, `uInt`; `linux/string.h`; `linux/kernel.h`.
- Integration role: shared implementation support for in-kernel zlib code, especially checksum computation and compression-format constants.
- Risks:
  Header comment explicitly says applications must not use it.
  Macro-heavy checksum loop can be easy to misuse if copied elsewhere.
  `zlib_adler32()` treats `buf == NULL` as the initializer case and returns `1L`; callers must know that convention.
- Study notes: this file is intentionally small and foundational. The most relevant executable logic is the chunked Adler-32 loop, bounded by `NMAX` to avoid 32-bit overflow during accumulation.
