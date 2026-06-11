# Research: sources/binutils-gdb/gas/testsuite/gas/s390/esa-reloc.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s390/esa-reloc.s`
Purpose: relocation coverage for ESA-format S/390 objects. Symbols/config: globals `foo/bar`; exercises many relocation suffixes (`@GOT`, `@PLT`, `@GOTOFF`, `@PLTOFF`, `PC16DBL`, etc.) in instructions and data words. Dependencies/integration: relocation parser and backend emission. Risks/study: key ABI/object-format test.
