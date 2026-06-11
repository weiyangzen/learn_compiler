# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/debug_str.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/debug_str.s`
Purpose: regression fixture for `.debug_str` contents starting with `"ZLIB"` but not actually being compressed. It documents a past BFD misdetection bug.

Important symbols/configuration: mergeable string section `.debug_str,"MS",%progbits,1` with `.string "ZLIB_VER_SUBREVISION 0"`. The first bytes intentionally mimic compressed-section magic.

Integration role: protects section-compression detection logic in BFD and related dumpers from false positives. It is explicitly tied to prior OOM behavior.

Risks/study notes: extremely targeted; changes to compression sniffing should be validated against this case.
