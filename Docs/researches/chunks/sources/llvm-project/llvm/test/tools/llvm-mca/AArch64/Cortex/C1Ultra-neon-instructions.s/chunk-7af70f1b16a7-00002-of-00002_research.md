## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-neon-instructions.s`

This chunk is a partial view of an LLVM `llvm-mca` regression test for AArch64 Cortex C1 Ultra NEON instruction modeling. The visible content is almost entirely `# CHECK-NEXT:` expectations, validating the per-instruction resource pressure table emitted by `llvm-mca` for many NEON/SIMD instructions.

Important visible symbols and patterns:
- `# CHECK-NEXT:` lines indicate FileCheck-based golden output matching.
- Each row ends with an AArch64 instruction mnemonic and operands, preceded by resource-pressure numeric columns such as `0.17`, `0.25`, `0.50`, `1.00`, `1.33`, `2.67`, `8.00`, or `-`.
- Covered instruction families include:
  - Loads/stores: `ld3r`, `ld4`, `ld4r`, `st1`, `st2`, `st3`, `st4`
  - Arithmetic/multiply: `mla`, `mls`, `mul`, `pmul`, `pmull`, `smlal`, `smlsl`, `smull`, `umlal`, `umlsl`, `umull`
  - Moves/immediates: `mov`, `movi`, `mvni`, `mvn`, `orr`, `orn`, `umov`, `smov`
  - Narrowing/widening/rounding: `xtn`, `xtn2`, `shrn`, `rshrn`, `sqxtn`, `uqxtn`, `sqshrn`, `uqshrn`
  - Saturating and signed/unsigned ops: `sqadd`, `uqadd`, `sqsub`, `uqsub`, `sqabs`, `sqneg`, `suqadd`, `usqadd`
  - Reductions/pairwise ops: `saddlp`, `uaddlp`, `saddlv`, `uaddlv`, `smaxv`, `umaxv`, `sminv`, `uminv`
  - Permutes/table ops: `tbl`, `tbx`, `trn1`, `trn2`, `uzp1`, `uzp2`, `zip1`, `zip2`
  - Shifts: `shl`, `sshl`, `ushl`, `sshr`, `ushr`, `sri`, `sli`, `srshr`, `urshr`, `sqshl`, `uqshl`

Dependencies and integration role:
- This is test data for LLVM’s AArch64 scheduling/performance model, specifically exercised through `llvm-mca`.
- It depends on LLVM test infrastructure conventions: assembly input plus FileCheck output assertions.
- The resource numbers encode expected behavior of the Cortex C1 Ultra model; changes here should correspond to intentional scheduler model or `llvm-mca` output changes.

Risks:
- The test is highly brittle by design: formatting, column count, resource names/order, or small model changes can invalidate many lines.
- Because rows are dense and repetitive, accidental copy/paste drift is easy, especially for related instructions with different post-index forms.
- Post-indexed memory instructions visibly add extra resource pressure columns (`0.13` sequences), so load/store addressing mode changes need careful review.
- Large structured store/load instructions such as `st4` have much larger modeled pressure; these are likely sensitive to model table updates.

Study notes:
- Treat this as a golden-output regression file, not executable algorithmic code.
- The final instruction operand on each row is the anchor for understanding what behavior is being checked.
- Similar instruction variants often differ only by vector width, lane form, or post-index addressing; compare rows within families when updating the model.
- For model work, regenerate/check with the exact `llvm-mca` invocation from the unavailable file header rather than hand-editing many numeric columns.
