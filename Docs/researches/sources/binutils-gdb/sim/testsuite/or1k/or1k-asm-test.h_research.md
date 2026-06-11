# Research: sources/binutils-gdb/sim/testsuite/or1k/or1k-asm-test.h

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/or1k-asm-test.h`
- Purpose/config: architecture-level OR1K macro library: register aliases, immediate loads, SPR access, SR flag manipulation, stack helpers, simulator `l.nop` conventions, reporting primitives, calls/returns, and BSS clearing. It is the lowest-level visible test-support layer.
- Key symbols/deps/integration/risks: especially important are `LOAD_IMMEDIATE`, `SET_SPR_SR_FLAGS`, `REPORT_REG_TO_CONSOLE`, `REPORT_BIT_TO_CONSOLE`, `CALL`, `RETURN_TO_LINK_REGISTER_R9`, and `CLEAR_BSS`. The study note is that many higher-level tests depend on simulator-specific `l.nop` side channels (`nop 1/2/4`), so this is both ABI and simulator-contract code.
