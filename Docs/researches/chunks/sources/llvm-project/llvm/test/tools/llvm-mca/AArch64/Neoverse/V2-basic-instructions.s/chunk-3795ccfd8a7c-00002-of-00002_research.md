## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V2-basic-instructions.s`

This chunk is the tail of an LLVM `llvm-mca` regression test for AArch64 Neoverse V2 basic instructions. The visible content is almost entirely `FileCheck` expectations, specifically `CHECK-NEXT` lines validating the resource pressure table emitted for individual instructions.

Purpose:
- Verifies Neoverse V2 scheduling/resource modeling for AArch64 instructions.
- Covers memory operations, logical/data-processing ops, moves, address generation, and branches.
- Ensures `llvm-mca` output remains stable for the modeled execution resources and instruction order.

Important visible configuration/symbols:
- `CHECK-NEXT` enforces exact consecutive output lines.
- The chunk starts mid-token with `HECK-NEXT`, likely because the source view begins inside a line.
- Instructions covered include:
  - Loads/stores: `ldr`, `str`, `ldtr`, `sttr`, `ldp`, `stp`, `ldnp`, `stnp`
  - Sign/zero-extending loads: `ldrsb`, `ldrsh`, `ldrsw`, `ldpsw`
  - SIMD/floating register memory forms: `b`, `h`, `s`, `d`, `q`
  - Logical ops: `and`, `ands`, `bic`, `bics`, `eor`, `eon`, `orr`, `orn`, `tst`
  - Move/immediate forms: `mov`, `movz`, `movk`, `msr`
  - Address/branch ops: `adr`, `adrp`, `tbz`, `tbnz`, `b`, `bl`, `br`, `blr`, `ret`, `eret`, `drps`
- `test` appears as a branch target label in checked output, but its definition is not visible in this chunk.

Dependencies/integration:
- Depends on LLVM’s AArch64 backend, Neoverse V2 scheduling model, `llvm-mca`, and `FileCheck`.
- Integrates as a target-specific test under `llvm/test/tools/llvm-mca/AArch64/Neoverse`.
- The numeric columns are expected resource pressure values; any scheduler model or formatter change can affect them.

Risks:
- Highly brittle: exact spacing, ordering, instruction aliases, and fractional resource values are checked.
- Large generated-style tables are hard to review manually; accidental drift can be missed or accepted wholesale.
- Alias printing matters: e.g. `mov` may represent different underlying encodings.
- Since the `RUN:` lines are not visible, this chunk alone does not show the exact `llvm-mca` invocation or check prefixes.

Study notes:
- Memory ops show distinct pressure patterns for scalar, vector, paired, pre/post-indexed, and unprivileged addressing forms.
- Writeback forms such as `[sp], #imm` and `[sp, #imm]!` often add extra resource usage versus plain offset forms.
- Integer logical instructions mostly concentrate on ALU-like resource columns with low fractional pressure.
- Some register moves show all `-`, suggesting they are modeled as eliminated or zero-resource aliases in this output.
- Branch and call instructions primarily pressure the early branch-related columns, with calls also touching additional resources.
