# Research: sources/binutils-gdb/libsframe/testsuite/libsframe.decode/frecnt-1.c

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/testsuite/libsframe.decode/frecnt-1.c`
- Decoder test for a single-function fixture (`DATA1`) that should yield one FDE with four FREs.
- Exercises file loading, `sframe_decode`, `sframe_decoder_get_num_fidx`, and `sframe_decoder_get_funcdesc_v2`.
- Integration role: minimal correctness check that decoded function descriptors expose expected FRE counts.
- Dependencies are the common test harness and public decoder API.
- Risks/study notes: uses `get_funcdesc_v2` even when current library version is V3-capable, reflecting the library’s compatibility surface for V2-style descriptor access.
