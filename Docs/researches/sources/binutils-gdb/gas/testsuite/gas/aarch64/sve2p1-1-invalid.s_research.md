# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-1-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-1-invalid.s`
Negative SVE2.1 reduction test for `addqv/andqv/smaxqv/...` and floating variants under invalid `movprfx` contexts, using `.irp` macros to expand many cases. The core rule being protected is that these reductions should not be accepted after destructive prefix forms.
