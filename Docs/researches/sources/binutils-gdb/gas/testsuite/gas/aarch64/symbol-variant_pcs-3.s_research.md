# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/symbol-variant_pcs-3.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/symbol-variant_pcs-3.s`
More detailed `.variant_pcs` test covering globals, direct calls, aliases, and `.set` rebinding, with the key comment that `STO_AARCH64_VARIANT_PCS` must not be affected by `.set`. The risk area is symbol-flag propagation through aliases versus actual symbol definitions.
