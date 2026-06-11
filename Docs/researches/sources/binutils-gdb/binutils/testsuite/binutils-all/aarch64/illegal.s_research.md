# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/illegal.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/illegal.s`
Purpose: AArch64 disassembly testcase for illegal encodings. It injects raw instructions with `.inst` that resemble valid opcodes but violate operand/qualifier constraints.

Important symbols/configuration: two explicit bad encodings, one `ldpsw` register hazard and one invalid `ldapur`-like qualifier pattern. Pure `.text` data with comments documenting expected illegality.

Integration role: checks that disassemblers classify these words as illegal/unallocated rather than prettifying them into valid mnemonics. This is important for decoder correctness and diagnostics.

Risks/study notes: coverage is intentionally narrow and marked incomplete. Decoder regressions around legality checks, especially operand alias rules, would show up here.
