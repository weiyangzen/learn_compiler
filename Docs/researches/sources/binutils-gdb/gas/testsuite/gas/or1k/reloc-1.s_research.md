# Research: sources/binutils-gdb/gas/testsuite/gas/or1k/reloc-1.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/or1k/reloc-1.s`
Purpose: relocation syntax matrix for OR1K ELF/TLS/GOT/PLT forms. Symbols/config: `hi/lo/ha`, `got`, `gotpchi/gotpclo`, `gotoff*`, `tlsgd*`, `tlsldm*`, `dtpoff*`, `gottpoff*`, `tpoff*`, `plta`, `po/gotpo`. Integration role: verifies assembler emits the correct relocation types for nearly all named OR1K reloc functions. Risks/study: many contexts are intentionally varied across ALU, memory, branch, and `adrp` forms.
