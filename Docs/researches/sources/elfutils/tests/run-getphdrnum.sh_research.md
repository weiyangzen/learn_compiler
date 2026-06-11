# Research: sources/elfutils/tests/run-getphdrnum.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-getphdrnum.sh`
Purpose: regression for extended ELF program-header counts (`PN_XNUM`) via both `readelf -h` display and `getphdrnum` helper.

Important symbols/configuration: a long comment shows the Python generator for `testfile-phdrs.elf`, with `e_phnum = 0xFFFF` and true count stored in section header `sh_info = 66000`. Two `testrun_compare` blocks validate both display and numeric extraction.

Dependencies/integration: depends on `src/readelf`, `getphdrnum`, and the synthetic ELF fixture. This is ABI/binary-tooling relevant because extended header count handling is a core ELF edge case.

Risks/study notes: the fixture is hand-constructed, so parser tolerance matters. The main study point is ELF extended numbering and the fallback to section-header metadata.
