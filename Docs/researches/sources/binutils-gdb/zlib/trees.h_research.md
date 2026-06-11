# Research: sources/binutils-gdb/zlib/trees.h

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/trees.h`
- Purpose: generated header containing precomputed static Huffman trees and length/distance code lookup tables used by deflate.
- Important symbols/configuration: `static_ltree`, `static_dtree`, `_dist_code`, `_length_code`, `base_length`, and `base_dist`; comments say it is auto-created with `-DGEN_TREES_H`.
- Dependencies/integration: included by `trees.c` on normal ANSI builds instead of regenerating tables at startup; values must match the DEFLATE canonical static tree definition and length/distance coding rules.
- Risks/study notes: generated data is effectively ABI/format-critical; editing by hand is unsafe; best studied alongside `tr_static_init()` in `trees.c`, which is the source of truth for regeneration.
