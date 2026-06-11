# Research: sources/elfutils/tests/run-readelf-fat-lto.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-fat-lto.sh`
- Purpose: verifies `readelf` decoding of DWARF5 `.debug_loclists` and `.debug_rnglists` inside a GCC `-ffat-lto-objects` object.
- Important mechanics: runs `readelf --debug-dump=loc --debug-dump=ranges -N -U` on `testfile-dwarf5-fat-lto.o`, so output stays raw and symbol/address decoration is suppressed.
- Dependencies: `test-subr.sh`, prebuilt `testfile-dwarf5-fat-lto.o`, `readelf`.
- Integration role: covers a niche producer format where LTO objects still carry normal object code plus DWARF5 list tables; ensures elfutils doesn’t mis-handle zero-based `start_length` entries and compact tables.
- Risks: narrow coverage; it checks one minimal table shape and one CU base only, so regressions in richer loclist/rnglist opcodes could still slip through.
- Study notes: the `-N -U` pairing is intentional here because the test cares about raw DWARF table decoding, not symbol lookup policy.
