## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/A64FX/A64FX-sve-instructions.s`

This chunk is a large LLVM lit/FileCheck test expectation block for `llvm-mca` scheduling analysis of AArch64 SVE instructions on the Fujitsu A64FX model. The visible source is assembly plus `# CHECK` / `# CHECK-NEXT` directives, not executable program logic. It validates both per-instruction summary fields and detailed resource-pressure accounting emitted by `llvm-mca`.

Important visible configuration/symbols:
- Target ISA surface: AArch64 SVE instructions across integer, predicate, floating-point, load/store, prefetch, saturating arithmetic, unpack/zip/uzp/trn, first-fault register ops, and vector-length-counting ops.
- Checked resources:
  - `A64FXIPBR`
  - `A64FXIPEAGA`
  - `A64FXIPEAGB`
  - `A64FXIPEXA`
  - `A64FXIPEXB`
  - `A64FXIPFLA`
  - `A64FXIPFLB`
  - `A64FXIPPR`
- Aggregate pressure in this visible section:
  - `A64FXIPEAGA`: `1390.00`
  - `A64FXIPEAGB`: `1376.00`
  - `A64FXIPEXA`: `599.00`
  - `A64FXIPEXB`: `256.00`
  - `A64FXIPFLA`: `4623.00`
  - `A64FXIPFLB`: `673.00`
  - `A64FXIPPR`: `340.00`
- Many instructions are checked with latency/throughput-like columns before the mnemonic, for example `uqinc*`, `uqdec*`, `uqsub`, `uunpk*`, `uxt*`, `zip*`, and `wrffr`.
- The resource-pressure table checks exact per-resource fractional costs for each instruction spelling.

Dependencies and integration role:
- Depends on LLVM’s lit test runner and FileCheck syntax.
- Depends on `llvm-mca` output formatting and the AArch64 A64FX scheduling model.
- Depends on the AArch64 assembler/disassembler accepting and printing canonical SVE instruction forms.
- This file is part of the regression suite for `llvm-mca`, guarding scheduler resource mappings, instruction recognition, and printed analysis stability for A64FX SVE.

Risks:
- Extremely brittle formatting: `CHECK-NEXT` requires exact line order, spacing, instruction aliases, and numeric formatting.
- Any legitimate scheduler-model adjustment, instruction alias canonicalization, or `llvm-mca` table-format change can cause widespread failures.
- The file is very large, so small model changes may require regenerating or carefully updating many expected lines.
- Because this is a partial chunk, the visible content does not show the `RUN:` lines, target flags, or the full instruction list setup.

Study notes:
- Treat this as a golden-output test, not as hand-written algorithmic code.
- Resource columns map directly to named A64FX execution resources; repeated `0.50/0.50`, `1.00`, or high values such as `fdiv`/`fsqrt` pressure encode expected pipeline usage.
- Load/store forms are especially useful for studying A64FX address-generation modeling: scalar base, vector base, indexed, gather/scatter, contiguous, non-temporal, first-fault, and structure load/store variants all have distinct pressure patterns.
- Predicate instructions mostly pressure `A64FXIPPR`, while many vector ALU/FP operations pressure `A64FXIPFLA`/`A64FXIPFLB`.
- System-ish SVE control operations like `mrs`, `msr`, `setffr`, and `movprfx` visibly have blank resource pressure in this table, which is likely intentional model behavior in this test.
