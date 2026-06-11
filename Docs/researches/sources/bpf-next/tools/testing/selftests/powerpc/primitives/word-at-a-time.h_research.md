# Research: sources/bpf-next/tools/testing/selftests/powerpc/primitives/word-at-a-time.h

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/word-at-a-time.h`
Purpose: imported PowerPC word-at-a-time/string-scan helpers plus the inline-asm implementation of `load_unaligned_zeropad()`. Important symbols/config: endian/word-size-specific `has_zero()/prep_zero_mask()/create_zero_mask()/find_zero()/zero_bytemask()`, `FIXUP_SECTION`, and `load_unaligned_zeropad()` using `PPC_LL` plus `EX_TABLE(1b, 3b)`. Integration role: actual primitive under test in this subtree. Risks/study notes: the inline asm depends on local exception-table support and on careful alignment/endian handling; subtle ABI or assembler differences would be hard to debug.
