# Research: sources/binutils-gdb/zlib/zlib.map

Source group: `group-000674-84d5309eada2`
Grouped report: `Docs/researches/groups/group-000674-84d5309eada2_research.md`

## `sources/binutils-gdb/zlib/zlib.map`
Purpose: ELF linker version script for shared-library symbol versioning.

- Important symbols/configuration:
  Version nodes progress from `ZLIB_1.2.0` through `ZLIB_1.2.12`. Each node exports newly added APIs such as `deflatePrime`, `inflateReset2`, `gzbuffer`, `uncompress2`, `gzfread`, `crc32_combine_gen`, and inherits prior nodes.
- Dependencies:
  Must stay aligned with the declarations and implementations in `zlib.h`/source files. It also marks many implementation symbols local, including helpers like `inflate_fast`, `inflate_table`, `zcalloc`, `zcfree`, and `z_errmsg`.
- Integration role:
  Controls which symbols are externally visible from the shared zlib and which historical version tag they carry. This preserves backward compatibility for dynamically linked consumers.
- ABI/binary-tooling relevance:
  Directly affects `ld`/`objdump`/runtime symbol resolution. Adding, removing, or moving a symbol between version nodes is an ABI change even if the C prototype is unchanged.
- Risks:
  Header/source/map drift can produce missing exports or accidental public symbols. The local wildcard `_ *` is broad and could hide or expose unintended names depending on toolchain/symbol naming.
- Study notes:
  Useful for reconstructing API evolution: each block roughly documents when a public function became part of the shared-library ABI.
