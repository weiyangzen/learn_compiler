## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N2-basic-instructions.s`

This chunk is the tail of an LLVM `llvm-mca` FileCheck-style test for AArch64 Neoverse N2 instruction scheduling/resource modeling. The visible content is entirely expected-output lines, mostly `# CHECK-NEXT:` rows, validating per-resource pressure values for individual instructions.

Purpose: it checks that `llvm-mca` reports the expected execution resource distribution for a broad set of basic AArch64 instructions on Neoverse N2. The visible cases cover paired loads/stores, non-temporal paired loads/stores, logical operations, move aliases, wide-immediate materialization, address-generation instructions, system register update, and branch/control-flow instructions.

Important symbols/configuration:
- `# CHECK-NEXT:` drives strict sequential matching against tool output.
- Resource pressure columns are numeric values such as `0.25`, `0.33`, `0.50`, `0.67`, `0.75`, `1.00`, with `-` for unused resources.
- Instruction spellings are canonicalized by the assembler/disassembler output, e.g. `mov` aliases for `orr`, immediate logical aliases, and zero-register forms.
- Labels/targets visible include `test`, immediate branch offsets like `#4`, `#-4`, `#134217724`, and bit-test branches to immediate or label targets.

Dependencies and integration role:
- Depends on LLVM’s lit/FileCheck test infrastructure and `llvm-mca` AArch64 scheduling model support.
- Integrates with the AArch64 Neoverse N2 backend model by pinning expected resource usage for instruction classes.
- This test is ABI/binary-tooling relevant because it validates assembler-visible instruction forms and microarchitectural modeling used by analysis tools rather than runtime behavior.

Notable instruction groups in this chunk:
- Pair load/store forms: `ldp`, `stp`, `ldnp`, `stnp` across `w/x/s/d/q` registers, including pre-indexed addressing.
- Logical immediates and register logical ops: `and`, `ands`, `eor`, `orr`, `orn`, `bic`, `bics`, `eon`, `tst`.
- Move/immediate materialization: `mov`, `movz`, `movk`, including zero-register and zero-immediate special cases.
- PC-relative addressing: `adr`, `adrp`.
- Branch/control flow: `tbz`, `tbnz`, `b`, `bl`, `br`, `blr`, `ret`, `eret`, `drps`.
- System instruction: `msr DAIFSet, #0`.

Risks:
- Very brittle formatting: spacing, alias selection, resource-column order, or printed immediates changing will break checks even if semantics remain valid.
- Any legitimate Neoverse N2 scheduling-model update requires coordinated updates to many numeric expectations.
- Alias-sensitive rows such as `mov`, `tst`, and immediate logical forms may fail if assembler/disassembler canonicalization changes.
- Since this is a partial chunk, the run lines, resource header names, and original assembly inputs are not visible here.

Study notes:
- Treat each row as a contract between the AArch64 scheduler model and `llvm-mca` output formatting.
- The repeated `0.25` logical-op rows suggest four equivalent execution resources for many simple integer ops in this model.
- Branch rows primarily consume the first two visible resources at `0.50`, while calls also show additional pressure later in the row.
- Load/store pairs show distinct resource distributions by element width and addressing mode, especially `q` pairs versus scalar/vector smaller widths.
