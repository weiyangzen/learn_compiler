# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/riscv/property.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/riscv/property.s`
Purpose: RISC-V GNU property-note fixture with conditional feature emission. Key symbols/config: `_start`, and under `__property_zicfilp_unlabeled__` or `__property_zicfiss__`, `.note.gnu.property` with property type `0xc0000000` and payload bits `0x1` or `0x2`. Integration: tests conditional assembly and readelf decoding of RISC-V feature notes. Risks/study: emitted content depends entirely on predefined macros from the build.
