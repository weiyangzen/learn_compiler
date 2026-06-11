## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3-basic-instructions.s`

This chunk is a FileCheck expectation block for an `llvm-mca` AArch64 Neoverse V3 instruction test. It validates exact per-instruction resource pressure/output rows for a broad slice of basic instructions, mostly memory, logical, move, address-generation, and control-flow operations.

Important visible symbols/configuration:
- `# CHECK-NEXT:` drives strict line-by-line matching against tool output.
- The checked payload is a table of resource-pressure values followed by the rendered instruction.
- Covered instruction families include:
  - Atomic/acquire loads: `ldar`, `ldarh`.
  - Unscaled loads/stores: `ldur*`, `stur*`, `prfum`.
  - Post-indexed and pre-indexed scalar/vector loads/stores: `ldr`, `str`, `ldrsb`, `ldrsh`, `ldrsw`.
  - Unprivileged transfer forms: `ldtr*`, `sttr*`.
  - Pair/non-temporal pair ops: `ldp`, `stp`, `ldnp`, `stnp`, `ldpsw`.
  - Logical/data-processing ops: `and`, `ands`, `eor`, `orr`, `orn`, `bic`, `bics`, `tst`, aliases like `mov`.
  - Immediate move/address ops: `movz`, `movk`, `adr`, `adrp`.
  - Control-flow/system ops: `tbz`, `tbnz`, `b`, `bl`, `br`, `blr`, `ret`, `eret`, `drps`, `msr DAIFSet`.
- Registers and addressing forms intentionally cover edge cases: `sp`, `wsp`, `xzr/wzr`, signed negative offsets, maximum positive scaled offsets, register-offset addressing, `uxtw`, `sxtw`, `sxtx`, `lsl`, and writeback `!`.

Dependencies/integration role:
- Depends on LLVM lit/FileCheck behavior and exact `llvm-mca` textual output.
- Depends on the AArch64 parser/printer accepting these mnemonics and aliases.
- Most importantly, it locks down the Neoverse V3 scheduling/resource model for these instructions.

Risks:
- Highly brittle to output formatting, column count/order, instruction alias printing, and scheduler-model tuning.
- Since this is a partial chunk, the resource-column headers and `RUN:` lines are not visible, so the numeric columns cannot be named from this excerpt alone.
- Model improvements may require many expected-number updates even when instruction parsing remains correct.

Study notes:
- Loads commonly show `0.33` pressure across visible load-resource columns; stores often show `0.50` on store-related columns.
- Writeback/post-indexed forms add extra small pressures such as `0.13` or `0.25`, reflecting address-update work.
- `ldpsw` and wide vector pair forms stand out with larger pressures like `1.00` or `0.67`.
- Some register moves and system operations show all dashes, suggesting no modeled pressure in this table for those aliases/forms.
