# Research: sources/binutils-gdb/zlib/inftrees.c

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/inftrees.c`
- Purpose: implements `inflate_table()`, which converts canonical Huffman code lengths into lookup tables used by inflate-side decoders.
- Important symbols/configuration: `MAXBITS` is 15; local `count[]` and `offs[]` build length histograms and symbol order; `lbase/lext` and `dbase/dext` map length/distance symbols to base values plus extra-bit counts; `inflate_copyright[]` is intentionally kept link-visible.
- Dependencies/integration: includes `zutil.h` and `inftrees.h`; uses `code`, `codetype`, `ENOUGH_LENS`, and `ENOUGH_DISTS`; this is the table builder consumed by inflate paths referenced in comments (`inflate.c`, `infback.c`).
- Risks/study notes: caller must guarantee `lens[]` entries are within `0..MAXBITS`; returns `-1` for over-subscribed/incomplete trees and `1` if the provided table arena is too small; logic around `root/drop/curr/low` is the key to understanding root-table vs sub-table layout.
