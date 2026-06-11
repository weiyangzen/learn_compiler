# Research: sources/elfutils/libdwelf/dwelf_scn_gnu_compressed_size.c

Source group: `group-004711-3097eadec8ef`
Grouped report: `Docs/researches/groups/group-004711-3097eadec8ef_research.md`

## `sources/elfutils/libdwelf/dwelf_scn_gnu_compressed_size.c`
Purpose: detect legacy GNU `ZLIB`-compressed sections and report uncompressed size. Important symbols: `dwelf_scn_gnu_compressed_size`, `SHF_ALLOC`/`SHT_NOBITS` rejection, 12-byte legacy header parse, `be64toh` size decode. Dependencies/integration: utility for consumers handling `.zdebug*` data. Risks/study notes: it only recognizes GNU-style compression, not generic ELF `SHF_COMPRESSED`; sanity check rejects impossible sizes.
