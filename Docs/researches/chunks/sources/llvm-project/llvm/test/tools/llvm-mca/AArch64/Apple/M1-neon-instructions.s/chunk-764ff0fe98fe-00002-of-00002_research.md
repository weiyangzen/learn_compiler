## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Apple/M1-neon-instructions.s`

This chunk is a partial view of an LLVM `llvm-mca` regression test for AArch64 Apple M1 NEON instruction modeling. The visible content is almost entirely `# CHECK-NEXT:` FileCheck expectations: each row verifies the resource-pressure table emitted by `llvm-mca` for one instruction form.

Important visible test mechanics:
- `CHECK-NEXT` enforces exact ordering and formatting of expected output.
- Rows consist of many resource columns using `-`, `0.25`, `0.33`, `0.50`, `0.67`, `1.00`, `1.33`, `1.50`, `2.00`, `2.67`, followed by the instruction text.
- No labels, functions, `RUN:` lines, or resource header are visible in this chunk, so the invocation and column names are unavailable here.

Instruction coverage in this chunk is broad NEON/SIMD:
- Byte/halfword reversal and table/permutation: `rev32`, `rev64`, `tbl`, `tbx`, `trn1`, `trn2`, `uzp1`, `uzp2`, `zip1`, `zip2`.
- Narrowing/widening and pairwise operations: `rshrn`, `shrn`, `xtn`, `saddl`, `uaddl`, `ssubl`, `usubl`, `saddlp`, `uaddlp`, `saddlv`, `uaddlv`.
- Signed/unsigned arithmetic and comparisons: `saba`, `uaba`, `sabd`, `uabd`, `smax`, `smin`, `umax`, `umin`, plus pairwise/vector reductions.
- Saturating and rounding forms: `sqabs`, `sqadd`, `sqsub`, `sqneg`, `sqshl`, `uqshl`, `sqrshrn`, `sqrshrun`, `uqshrn`, `uqrshrn`, `sqxtn`, `uqxtn`, `sqxtun`.
- Multiply/dot-product forms: `smlal`, `smlsl`, `smull`, `umlal`, `umlsl`, `umull`, `sdot`, `udot`, `sqdmulh`, `sqrdmulh`, `sqdmlal`, `sqdmlsl`, `sqdmull`.
- Shift/insert/extract/move/conversion forms: `shl`, `sshl`, `ushl`, `sshr`, `ushr`, `srshr`, `urshr`, `sri`, `sli`, `smov`, `umov`, `scvtf`, `ucvtf`.
- NEON stores: `st1`, `st2`, `st3`, `st4`, including single-lane, multi-register, and post-indexed addressing forms.

Dependencies and integration role:
- Depends on LLVM’s AArch64 assembler/disassembler naming, `llvm-mca` output format, FileCheck, and the Apple M1 scheduling/resource model.
- Acts as a dense ABI/binary-tooling-relevant regression test: it ensures `llvm-mca` continues to model many NEON encodings with stable resource pressure on Apple M1.
- Store and scalar move rows show interaction beyond pure SIMD execution resources, including memory/store pressure and scalar/vector transfer resources.

Risks and maintenance notes:
- The test is intentionally brittle: small scheduler-model or formatting changes can require large expected-output updates.
- Exact `CHECK-NEXT` sequencing catches accidental reordering or missing instruction cases, but makes partial edits error-prone.
- Because this is a partial chunk, the actual assembly inputs and resource-column labels are not visible; do not interpret specific columns without the missing header.
- Repeated fractional patterns suggest many instructions share the same modeled pipes, while stores and multiply-accumulate forms have distinct extra pressure worth preserving carefully.
