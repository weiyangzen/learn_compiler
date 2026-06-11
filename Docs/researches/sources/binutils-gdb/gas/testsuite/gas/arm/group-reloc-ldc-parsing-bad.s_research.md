# Research: sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldc-parsing-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldc-parsing-bad.s`
Purpose: negative parsing test for LDC/VFP group relocations. Important symbols/config: nonexistent `_nc` variants and bogus `#:foo:` applied to `ldc/stc` and VFP load/store families. Dependencies: relocation parser. Integration role: rejects unsupported relocation classes before encoding. Risks/study: one line has `vldr d0 FIXME`, showing historically shaky support area.
