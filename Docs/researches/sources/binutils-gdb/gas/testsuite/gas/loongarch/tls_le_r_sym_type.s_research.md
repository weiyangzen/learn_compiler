# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/tls_le_r_sym_type.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/tls_le_r_sym_type.s`
Purpose: positive test for the new TLS LE `_r` relocation sequence. Important symbols/config: `f:`, `%le_hi20_r`, `%le_add_r`, `%le_lo12_r`, `$tp`, and a store through the computed thread-local address. Dependencies/integration: validates the intended three-instruction TLS LE pattern. Risks/study notes: short and important; this is the clearest example of the `_r` TLS form.
