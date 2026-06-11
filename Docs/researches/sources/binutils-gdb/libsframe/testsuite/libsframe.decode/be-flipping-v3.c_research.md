# Research: sources/binutils-gdb/libsframe/testsuite/libsframe.decode/be-flipping-v3.c

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/testsuite/libsframe.decode/be-flipping-v3.c`
- Regression test for decoding a big-endian SFrame V3 flex-FDE payload on hosts that may be little-endian.
- Reads fixture `DATA-BE-V3`, calls `sframe_decode`, then validates FDE count, FRE count, one decoded FRE, and flex register-control metadata.
- Important checks: third FRE CFA offset is `0xa0`, RA register encodes as `r16`, FP register encodes as `r17`.
- Dependencies: `sframe-test.h`, file I/O/stat, and decoder/accessor APIs including `sframe_get_fre_udata` plus V3 flex macros.
- Integration role: verifies endianness flipping reaches not just headers/FDEs but also V3 flex FRE datawords.
- Risks/study notes: test exercises only one fixture and one FRE index; it is strong for flex control-word flipping but not for full dump/search behavior.
