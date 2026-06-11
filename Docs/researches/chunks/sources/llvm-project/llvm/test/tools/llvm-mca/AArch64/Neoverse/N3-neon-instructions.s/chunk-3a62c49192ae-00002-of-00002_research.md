## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N3-neon-instructions.s`

This chunk is the tail of an LLVM `llvm-mca` regression test for AArch64 Neoverse N3 NEON instruction modeling. The visible content is almost entirely `# CHECK-NEXT:` FileCheck expectations: each line asserts the next resource-pressure/output row for a specific instruction form.

Important visible coverage includes NEON shift/narrow/widen operations (`sri`, `srshl`, `sshl`, `sshll`, `uqshrn`, `ushll`, `xtn`), vector stores (`st1` through `st4`, including post-indexed addressing and lane stores), table lookup/shuffle operations (`tbl`, `tbx`, `trn`, `uzp`, `zip`), arithmetic and saturating ops (`sub`, `suqadd`, `uaddl`, `uaddw`, `uqadd`, `uqsub`, `usqadd`), reductions (`uaddlv`, `umaxv`, `uminv`), conversion/estimate ops (`ucvtf`, `urecpe`, `ursqrte`), dot product (`udot`), multiply long/accumulate forms (`umlal`, `umlsl`, `umull`), and scalar/vector lane moves (`umov`, `smov`, `mov` aliases).

The numeric columns before each instruction are expected scheduling/resource values. Repeated patterns such as `0.50 0.50`, `1.00`, `1.50`, `2.00`, and post-index extra `0.25` columns encode the modeled pressure distribution for N3. The dependency is on LLVM’s AArch64 assembler/disassembler naming, `llvm-mca` scheduling model output formatting, and FileCheck’s strict `CHECK-NEXT` ordering.

Integration role: this file acts as a golden-output test for N3 NEON scheduling data. Any change to AArch64 instruction aliases, printed operands, resource names/order, or Neoverse N3 scheduling model values can break these checks even if generated code remains semantically valid.

Risks: the test is highly brittle because it validates exact textual output and exact row order. Small formatting changes in `llvm-mca`, mnemonic alias changes such as `umov`/`mov`, or legitimate scheduling-model updates require coordinated updates across many adjacent `CHECK-NEXT` lines. The chunk is partial, so run commands, header checks, and the corresponding assembly input lines are not visible here.

Study notes: read these rows as expected machine-model facts, not executable assembly logic. The most useful comparison points are instruction families: widening add/sub forms generally show `0.50 0.50`, many saturating shift/narrow forms show `1.00`, multi-register stores scale with register count, and table lookup pressure increases with table size.
