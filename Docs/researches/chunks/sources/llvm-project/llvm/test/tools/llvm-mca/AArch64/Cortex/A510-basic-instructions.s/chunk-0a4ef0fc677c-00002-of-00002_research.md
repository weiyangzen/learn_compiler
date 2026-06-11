## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A510-basic-instructions.s`

This chunk is an `llvm-mca` expectation block for AArch64 Cortex-A510 instruction modeling. It does not define program logic; it pins expected per-instruction resource usage/throughput outputs using `# CHECK-NEXT:` lines, so the test fails if `llvm-mca` changes its scheduling classification or printed order.

Important visible coverage:
- Paired memory ops: `ldp/stp`, `ldpsw`, `ldnp/stnp`, including plain, post-index (`[xN], #imm`), and pre-index (`[xN, #imm]!`) forms.
- Scalar/vector width variants: `w/x`, `s/d/q`.
- Integer ALU/logical/move/address-gen ops: `mov`, `movz`, `movk`, `and`, `bic`, `orr`, `orn`, `ands`, `bics`, `tst`, `adr`, `adrp`.
- Control flow ops: `tbz`, `tbnz`, `b`, `br`, `blr`, `ret`, `eret`, `drps`.

Dependencies and configuration visible in the chunk:
- `FileCheck`-style directives: `# CHECK-NEXT:` requires exact next-line matches, making this a strict golden-output test.
- The numeric matrix before each mnemonic is the `llvm-mca` expected resource distribution/throughput printout. The exact column meanings are not visible in this chunk, but the test clearly depends on stable column count/order and stable decimal formatting such as `1.00` and `0.33`.

Integration role:
- Acts as a regression test for LLVM’s Cortex-A510 scheduling model as surfaced through `llvm-mca`.
- Verifies that instruction forms which are semantically related but encoded differently still map to the expected modeled resources.
- Serves as ABI/tooling-relevant validation because assembler encodings and microarchitectural scheduling reports must stay consistent for downstream analysis tooling.

Risks:
- Extremely brittle to benign output-format or model-tuning changes because every row is exact and ordered.
- The chunk mixes many opcode families in one linear expectation stream, so a small upstream change can cascade into many failing lines.
- Because only a partial file is visible, invocation details and resource-column labels are missing; edits should avoid assuming what unlabeled columns represent.

Study notes:
- Loads often show two `1.00` entries while stores often show one, suggesting different modeled pipeline/resource consumption for read vs write forms.
- Simple ALU/move/address ops consistently show `0.33` in the first three columns here, implying a shared low-cost execution class in this model output.
- Branch-family instructions in this chunk consistently light up a later single column with `1.00`, separating control-flow handling from ALU/load-store classes.
- When reading or modifying this test, treat it as a specification of `llvm-mca` textual output, not as executable assembly behavior.
