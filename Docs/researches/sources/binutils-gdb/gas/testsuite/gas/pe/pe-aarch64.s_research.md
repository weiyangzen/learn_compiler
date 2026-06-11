# Research: sources/binutils-gdb/gas/testsuite/gas/pe/pe-aarch64.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pe/pe-aarch64.s`
Purpose: AArch64 PE/COFF relocation matrix. Symbols/config: local `foo`, external-ish `bar`, literal `.long/.word/.dword/.xword`, `.rva`, branches (`b/bl/cbz/tbz`), `adrp/adr`, `:lo12:` load/store/add forms across positive and negative addends. Integration role: validates mapping from AArch64 syntax to PE relocation types like `ADDR32`, `ADDR64`, `RVA`, `BRANCH26`, `ADR_HI21`, and LO12 variants. Risks/study: excellent reference for how PE relocation coverage is induced from normal AArch64 syntax.
