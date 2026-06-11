# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-ldst.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-ldst.s`
Positive MVE load/store-multiple test using `.arch_extension dsp` and `.arch_extension mve` in Thumb mode, with `.irp` loops over writeback base registers for `vldmia/vldmdb/vstmia/vstmdb`. It targets base-register admissibility and mnemonic decoding; watch for regressions in register-class filtering or writeback syntax.
