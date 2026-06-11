## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Andes45/rvv-vlseg-vsseg.s`

Partial view of an LLVM `llvm-mca` regression test for RISC-V RVV segment store instructions on the Andes45 scheduling model. This chunk is entirely `FileCheck` expectations, mostly `CHECK-NEXT` rows validating per-instruction resource/pressure output.

Important visible symbols/configuration:

- Uses RVV setup instructions like `vsetvli zero, zero, e8/e16/e32/e64, mf8/mf4/mf2/m1/m2/m4, tu, mu`.
- Checks indexed vector segment stores:
  - `vsuxseg8ei16.v`, `vsuxseg8ei32.v`, `vsuxseg8ei64.v`
  - `vsoxseg2ei*` through `vsoxseg8ei*`
- Operands are consistently `v8, (a0), v16`, so the test isolates scheduling/resource behavior rather than operand variation.
- Expected numeric columns show `vsetvli` at `1.00` in one resource column, while segment stores consume much larger values in a later column.
- Store pressure scales visibly with segment count, element/index width, and LMUL, with some larger LMUL cases adding an extra unit, e.g. `257.00`, `515.00`, `385.00`.

Dependencies and integration role:

- Depends on LLVM lit/FileCheck and stable `llvm-mca` text output formatting.
- Depends on RISC-V vector assembly parsing and the Andes45 processor/scheduling model.
- Acts as a regression lock for Andes45 RVV segment-store resource accounting, especially ordered indexed stores `vsoxseg*` and unordered indexed stores `vsuxseg*`.

Risks:

- Very brittle to formatting or column-order changes in `llvm-mca` output because every row uses exact `CHECK-NEXT`.
- Numeric expectations are tightly coupled to Andes45 scheduling model internals; legitimate model refinements will require broad test updates.
- The repetitive table makes copy/paste errors easy, especially across similar `vsetvli` configurations and segment widths.
- This chunk is partial, so RUN lines, target attributes, and earlier coverage cannot be confirmed here.

Study notes:

- Read each pair as “configure vector type with `vsetvli`, then check one segment store under that configuration.”
- The test is more about microarchitectural modeling than instruction semantics.
- The visible pattern is useful for auditing whether resource pressure grows consistently across `NFIELDS` 2-8 and LMUL changes.
