## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Apple/M1-basic-instructions.s`

This chunk is the tail of an LLVM `llvm-mca` lit/FileCheck test for AArch64 Apple M1 scheduling/resource modeling. The visible content is almost entirely `# CHECK-NEXT:` expectations for resource-pressure rows emitted by `llvm-mca`, each ending with the instruction whose modeled behavior is being asserted.

Purpose:
- Validates Apple M1 resource usage for a broad set of AArch64 instructions.
- This chunk focuses heavily on memory operations and then transitions into logical/immediate, move, system-register, address-generation, and branch/control-flow instructions.
- The repeated numeric columns such as `0.25`, `0.50`, `1.00`, and `0.33` encode expected per-resource pressure distribution.

Important visible instruction groups:
- Post-indexed and pre-indexed scalar loads/stores:
  - `ldr`, `str`, `ldrsb`, `ldrsh`, `ldrsw`, `ldrb`, `ldrh`, `strb`, `strh`
  - Uses integer, FP/SIMD scalar/vector registers, `sp`, `xzr/wzr`, positive and negative immediates.
- Unprivileged loads/stores:
  - `ldtr*`, `sttr*`
- Unsigned-offset and register-offset addressing:
  - Includes immediates up to encoding limits like `#32760`, `#16380`, `#8190`, `#4095`, `#65520`
  - Register offset forms include `uxtw`, `sxtw`, `sxtx`, `lsl`, and scaled variants.
- Pair load/store instructions:
  - `ldp`, `stp`, `ldpsw`, `ldnp`, `stnp`
  - Covers integer, FP/SIMD `s/d/q`, post-index, pre-index, signed offsets, and non-temporal pair forms.
- Logical and move-family instructions:
  - Immediate logicals: `and`, `ands`, `eor`
  - Register logicals: `and`, `bic`, `eon`, `eor`, `orr`, `orn`, `bics`, `tst`
  - Move aliases and wide moves: `mov`, `movz`, `movk`
- System/address/control-flow:
  - `msr DAIFSet, #0`
  - `adr`, `adrp`
  - `tbz`, `tbnz`, `b`, `bl`, `br`, `blr`, `ret`, `eret`, `drps`

Dependencies and integration role:
- Depends on LLVM lit/FileCheck mechanics through `# CHECK-NEXT:` directives.
- Depends on `llvm-mca` output format remaining stable, especially resource column order and instruction printing.
- Depends on the AArch64 Apple M1 scheduling model producing these exact resource pressures.
- Integrates as a regression test for backend scheduling-model changes, assembler/disassembler formatting changes visible to `llvm-mca`, and instruction alias rendering.

Risks:
- Very brittle to formatting changes: spacing, alias choices such as `mov`, and immediate rendering must match exactly.
- Resource-model updates for Apple M1 will require large synchronized expectation updates.
- The file is broad and repetitive, so accidental column drift or copy/paste errors are easy to miss during review.
- Since this is a partial chunk, the run line, resource header, and earlier instruction coverage are not visible here.

Study notes:
- Treat each row as a contract between one AArch64 instruction form and expected Apple M1 resource pressure.
- Memory operations with writeback show additional pressure in the early `0.25` columns compared with plain unsigned-offset loads/stores.
- Register-offset addressing forms visibly add pressure in both the address-generation-like columns and load/store columns.
- Store-pair rows often include extra `0.33` pressure columns, while load-pair rows mostly show load-side pressure only.
- Branches consume front-end/control-flow resources; indirect branches and returns additionally show a `1.00` column not present on simple direct branches.
