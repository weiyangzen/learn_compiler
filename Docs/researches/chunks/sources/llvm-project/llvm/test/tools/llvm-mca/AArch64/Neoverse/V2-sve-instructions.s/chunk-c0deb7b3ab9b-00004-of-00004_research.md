## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V2-sve-instructions.s`

This chunk is a partial view of an LLVM `llvm-mca` regression test for AArch64 Neoverse V2 SVE instructions. The visible content is almost entirely `# CHECK-NEXT:` expectations, likely validating a resource-pressure table emitted by `llvm-mca`.

Purpose: ensure many SVE instruction forms continue to map to the expected Neoverse V2 scheduling/resource model. The checked rows pair per-resource numeric pressure values such as `0.25`, `0.50`, `1.00`, `1.50`, `2.50`, `11.00`, and `20.00` with exact disassembled instruction text.

Important visible instruction groups include:

- SVE stores: `stnt1d`, `stnt1h`, `stnt1w`, `str pN`, `str zN`
- Integer arithmetic and saturating arithmetic: `sub`, `subr`, `suqadd`, `uqadd`, `uqsub`, `uqsubr`, `usqadd`
- Widening/narrowing/unpack operations: `subhnb`, `subhnt`, `sunpkhi`, `sunpklo`, `uunpkhi`, `uunpklo`, `uqxtnb`, `uqxtnt`
- Predicate and vector permutes: `tbl`, `tbx`, `trn1`, `trn2`, `uzp1`, `uzp2`, `zip1`, `zip2`
- Reductions and horizontal operations: `uaddv`, `umaxv`, `uminv`
- Conversion/division/estimate operations: `ucvtf`, `udiv`, `udivr`, `urecpe`, `ursqrte`
- Dot/product and multiply families: `udot`, `ummla`, `usmmla`, `umlalb`, `umlalt`, `umlslb`, `umlslt`, `umullb`, `umullt`, `umulh`
- Predicate count/inc/dec forms: `uqdecb`, `uqdecd`, `uqdech`, `uqdecp`, `uqdecw`, `uqincb`, `uqincd`, `uqinch`, `uqincp`, `uqincw`
- Loop predicate and first-fault register ops: `whilege`, `whilerw`, `whilewr`, `wrffr`
- Shift/round/saturating shift forms: `uqrshl`, `uqrshlr`, `uqrshrnb`, `uqrshrnt`, `uqshl`, `uqshlr`, `uqshrnb`, `uqshrnt`, `urshl`, `urshlr`, `urshr`, `ursra`, `ushllb`, `ushllt`, `usra`
- Crypto/bitwise-style rotate op: `xar`

Dependencies visible from the chunk are LLVM’s FileCheck syntax, `llvm-mca` output formatting, AArch64 SVE assembly syntax, and the Neoverse V2 scheduling/resource model. The file’s unseen `RUN:` lines and actual input instruction body are not visible here, so the exact invocation and check prefix setup cannot be confirmed from this chunk alone.

Integration role: this test anchors ABI/binary-tooling-relevant behavior in the assembler/disassembler plus machine scheduling model path. A change to instruction recognition, printed operand spelling, resource names/order, or Neoverse V2 itinerary values can break these exact checks.

Risks: the test is highly brittle by design. Small formatting changes in `llvm-mca`, resource-column reordering, or intentional scheduling-model updates require synchronized regeneration of many `CHECK-NEXT` lines. Because the chunk starts mid-output and contains only expected lines, local edits are risky without regenerating the full test output from the same tool invocation.

Study notes: read each row as “expected per-resource pressure for this exact instruction form.” The most useful patterns are the differences between predicate vs vector permutes, scalar/predicate count instructions vs vector forms, low-cost vector integer ops at `0.25` across vector pipes, higher-cost reductions, and very high-cost unsigned division rows.
