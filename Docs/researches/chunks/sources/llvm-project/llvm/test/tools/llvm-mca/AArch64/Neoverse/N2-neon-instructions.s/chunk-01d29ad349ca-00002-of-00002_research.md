## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N2-neon-instructions.s`

This chunk is the latter part of an LLVM `llvm-mca` regression test for AArch64 Neoverse N2 NEON instruction scheduling/resource modeling. The visible content is almost entirely `# CHECK-NEXT:` FileCheck expectations: each row asserts the reported resource pressure/distribution for a specific instruction form.

Important visible coverage includes signed saturating arithmetic and shifts (`sqdmull`, `sqneg`, `sqrdmlah`, `sqrdmlsh`, `sqrshl`, `sqshl`, `sqxtn`), unsigned counterparts (`uaddl`, `uaddlv`, `uqadd`, `uqrshl`, `uqshl`, `uqxtn`), vector table/permutation operations (`tbl`, `tbx`, `trn1/2`, `uzp1/2`, `zip1/2`), vector stores (`st1` through `st4`, including lane stores and post-indexed forms), widening/narrowing operations (`sshll`, `ushll`, `xtn`), scalar/vector moves (`umov`, `smov`, aliases such as `mov w0, v0.s[1]`), dot product (`udot`), and conversion/estimate instructions (`ucvtf`, `urecpe`, `ursqrte`).

The key “configuration” here is the expected numeric resource usage columns. Most arithmetic/permutation instructions show paired pressures such as `0.50 0.50` or single-lane/shift forms at `1.00`; table lookup costs scale with table size, for example `tbl` rising to `2.00 2.00` for four registers and `tbx` rising to `4.00 4.00`. Store instructions exercise memory pipes plus address-generation/update costs, with post-indexed forms adding visible `0.25` entries in additional columns.

Dependencies are implicit in the LLVM test harness: this file depends on `llvm-mca` producing stable Neoverse N2 scheduling output and on FileCheck matching exact adjacent lines. The chunk itself has no functions or reusable symbols; the important symbols are AArch64 mnemonics and operand forms.

Its integration role is to lock down the Neoverse N2 scheduling model for a broad NEON instruction surface. Changes to AArch64 scheduling definitions, instruction aliases, formatting, or resource names/order can cause this test to fail even when assembly semantics are unchanged.

Risks: the test is highly brittle because every row uses exact spacing, numeric pressure values, and `CHECK-NEXT` ordering. It is valuable for detecting model drift, but updates are noisy and require confidence that changed numbers reflect an intentional scheduling-model correction rather than formatter churn or accidental instruction remapping.

Study notes: read this as a resource-model oracle, not executable algorithmic code. Patterns worth noting are scalar vs vector cost differences, 64-bit/128-bit lane width effects, scaling behavior for multi-register stores/table ops, and extra resource usage on post-indexed memory forms.
