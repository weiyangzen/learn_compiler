# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p2.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p2.s`
Positive test for SME2.2-style tuple `fmul` over pair and quad groups, in both tuple+scalar and tuple+tuple forms. It spans `.h/.s/.d`, edge registers near `z31`, and symmetric/asymmetric operand placement; integration-wise this exercises new tuple floating-point multiply encodings. Study note: there is no negative companion in the prompt, so this file mainly documents the legal surface by example.
