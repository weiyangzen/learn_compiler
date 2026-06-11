## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-basic-instructions.s`

This chunk is a FileCheck expectation block for an LLVM `llvm-mca` AArch64 scheduling-model test, targeting Cortex C1 Ultra behavior. It validates per-instruction resource pressure/output rows for many scalar, floating-point, branch, and memory instructions.

Important visible content:
- `# CHECK-NEXT:` lines assert exact consecutive `llvm-mca` output.
- The checked output is a wide resource-usage table followed by the disassembled instruction.
- Instruction families covered here include:
  - FP/int conversion and moves: `fcvt*`, `scvtf`, `ucvtf`, `fmov`
  - Literal loads and prefetches: `ldr`, `ldrsw`, `prfm`
  - Exclusive/acquire/release atomics: `ldxr`, `stxr`, `ldaxr`, `stlxr`, `ldar`, `stlr`
  - Unscaled/unprivileged memory ops: `ldur`, `stur`, `ldtr`, `sttr`
  - Post-indexed and pre-indexed loads/stores across GPR and SIMD/FP registers
  - Register-offset addressing variants using `uxtw`, `sxtw`, `sxtx`, `lsl`
  - Pair and non-temporal pair ops: `ldp`, `stp`, `ldnp`, `stnp`, `ldpsw`
  - Logical/immediate/register ops: `and`, `ands`, `eor`, `orr`, `bic`, `bics`, `tst`, `mov*`
  - PC-relative/system/branch ops: `adr`, `adrp`, `msr DAIFSet`, `tbz`, `tbnz`, `b`, `bl`, `br`, `blr`, `ret`, `eret`, `drps`

Dependencies and integration:
- Depends on LLVM’s AArch64 assembler/disassembler accepting these instruction forms.
- Depends on the Cortex C1 Ultra scheduling/resource model used by `llvm-mca`.
- Depends on LLVM lit/FileCheck semantics, especially strict `CHECK-NEXT` ordering.
- Integrates as a regression test: any scheduling-model, itinerary/resource-name, printer-format, or instruction-classification change can alter these rows.

Risks:
- Very brittle by design: whitespace, column count, resource ordering, or mnemonic formatting changes can fail the test.
- The chunk is only expected output; the actual `RUN:` lines, target triple, CPU selection, and input instruction lines are not visible here.
- Many checks encode fractional resource pressure such as `0.13`, `0.17`, `0.25`, `0.33`, `0.50`, `0.75`, `1.00`; rounding or model normalization changes may cause broad churn.
- Memory-addressing coverage is dense, so one backend classification change can produce many nearby failures.

Study notes:
- Treat each row as a contract between AArch64 MC decoding and the Cortex C1 Ultra scheduling model.
- The visible pattern suggests this test is intended for broad “basic instruction” coverage rather than one narrow behavior.
- For debugging failures, compare the final mnemonic first, then inspect which resource columns changed; unchanged mnemonic with changed numbers points to scheduling/resource-model updates, while changed mnemonic text points to assembler/disassembler formatting.
