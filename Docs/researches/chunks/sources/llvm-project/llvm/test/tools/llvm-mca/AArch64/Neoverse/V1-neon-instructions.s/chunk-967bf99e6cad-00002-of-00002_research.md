## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-neon-instructions.s`

This chunk is the tail of a large LLVM `llvm-mca` regression test for AArch64 Neoverse V1 NEON instruction modeling. The visible content is entirely `# CHECK-NEXT:` FileCheck expectations, validating the exact per-instruction resource-pressure table emitted by `llvm-mca`.

Purpose:
- Verifies scheduling/resource modeling for many AArch64 NEON/SIMD instructions on the Neoverse V1 CPU model.
- The checked rows map instruction forms to expected fractional usage across processor resources.
- Covered instruction families include signed/unsigned widening multiply/add/subtract, saturating arithmetic, narrowing/shifting, vector stores, table lookup, lane moves, pairwise/reduction ops, transpose/zip/unzip, and conversion instructions.

Important visible instruction groups:
- Signed multiply/widening: `smlal`, `smlal2`, `smlsl`, `smlsl2`, `smull`, `smull2`.
- Saturating signed arithmetic and shifts: `sqabs`, `sqadd`, `sqdmlal`, `sqdmlsl`, `sqdmulh`, `sqrdmulh`, `sqneg`, `sqrshl`, `sqshl`, `sqshrn`, `sqxtn`, `sqxtun`.
- Integer shifts/extends: `sshl`, `sshll`, `sshr`, `ssra`, `ushl`, `ushll`, `ushr`, `usra`.
- NEON structure stores: `st1`, `st2`, `st3`, `st4`, including multi-register, lane, post-index immediate, and register-offset forms.
- Table/permutation: `tbl`, `tbx`, `trn1`, `trn2`, `uzp1`, `uzp2`, `zip1`, `zip2`.
- Unsigned arithmetic/reductions: `uaba`, `uabal`, `uabd`, `uabdl`, `uadalp`, `uaddl`, `uaddlp`, `uaddlv`, `uaddw`, `umax`, `umaxp`, `umaxv`, `umin`, `uminp`, `uminv`.
- Unsigned multiply/widening: `umlal`, `umlal2`, `umlsl`, `umlsl2`, `umull`, `umull2`.
- Scalar/vector moves and conversion: `umov`, `smov`, aliases rendered as `mov`, and `ucvtf`.

Dependencies and integration:
- Depends on LLVM lit/FileCheck behavior: every line uses `CHECK-NEXT`, so output ordering and formatting are part of the contract.
- Depends on `llvm-mca`’s AArch64 backend, Neoverse V1 scheduling model, instruction decoding, alias printing, and resource-name/table formatting.
- Acts as an ABI/binary-tooling-relevant regression test because it validates machine-instruction performance modeling used by compiler and assembly-analysis tooling.

Risks:
- Extremely brittle formatting: whitespace, decimal precision, instruction aliases, or resource-column changes can break the test even if semantics are unchanged.
- Because many rows use repeated canonical operands like `v0.*`, this tests scheduling/resource classification more than operand-specific hazards.
- Post-index store rows include extra resource usage, so changes to address-generation modeling can affect these expectations.
- Alias-sensitive rows such as `umov` producing `mov` and `smov`/`umov` forms can fail if assembler/disassembler canonicalization changes.

Study notes:
- Read each row as “expected resource pressure for this exact instruction form.”
- Common patterns visible here: simple vector integer ops often show `0.25` across four SIMD resources; many multiply/shift/narrow forms show paired `0.50` usage; wider or multi-register stores scale to `1.00`, `1.50`, `2.00`, or `3.00`.
- The store section is useful for understanding how Neoverse V1 models vector memory throughput and post-index address updates.
- The table lookup section shows `tbl`/`tbx` cost scaling with register-list length, especially `tbx` with 3-4 source vectors.
