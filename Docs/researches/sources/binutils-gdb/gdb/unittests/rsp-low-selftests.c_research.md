# Research: sources/binutils-gdb/gdb/unittests/rsp-low-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/rsp-low-selftests.c`
- Purpose: tests low-level remote-serial-protocol helpers `hex2bin` and `hex2str`.
- Important symbols: `test_hex2bin_byte_vector`, `test_hex2str`, `gdb::byte_vector`.
- Dependencies: `gdbsupport/rsp-low.h`, `gdbsupport/selftest.h`.
- Integration role: validates tolerant decoding of odd-length hex strings and bounded string extraction used in RSP packet processing.
- Risks/study notes: odd-length inputs are truncated rather than rejected; callers relying on strict validation would need checks outside these helpers.
