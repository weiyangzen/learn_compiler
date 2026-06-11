# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/ginsn-ldst-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/ginsn-ldst-1.s`
Purpose: AArch64 SCFI/ginsn coverage for many load/store shapes, especially writeback on `sp`. Symbols/config: `foo`; pre/post-indexed `stp/ldp/ldr/str`, FP/vector widths, store-tag instructions, `ldpsw/ldrsw`, signed-extending loads, and byte/halfword forms. Dependencies/integration: SCFI must synthesize stack-pointer arithmetic from writeback forms. Risks/study: high-value input for CFA tracking logic.
