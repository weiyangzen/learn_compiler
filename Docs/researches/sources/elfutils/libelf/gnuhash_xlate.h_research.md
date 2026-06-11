# Research: sources/elfutils/libelf/gnuhash_xlate.h

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gnuhash_xlate.h`
Special-case converter for `ELF_T_GNUHASH`, needed because 64-bit GNU hash tables mix 32-bit control words with 64-bit bloom words. The function swaps the first four 32-bit words, then `bitmask_words` 64-bit bloom entries, then the remaining 32-bit chains, falling back to raw `memmove` for trailing partial data. Study note: this is a good example of why some ELF section types cannot be handled by record-by-record macro generation.
