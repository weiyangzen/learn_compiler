## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Andes45/rvv-comparison.s`

This chunk is a generated/checked LLVM test region for `llvm-mca` scheduling/resource modeling of RISC-V Vector comparison instructions on an Andes45 target model. The visible content is almost entirely `FileCheck` expectations using `# CHECK-NEXT:` lines, verifying per-instruction resource pressure/output rows for repeated `vsetvli` plus vector mask comparison instructions across SEW/LMUL combinations.

Important visible symbols and instruction families:

- `vsetvli t3, zero, e{8,16,32,64}, m{f8,f4,f2,1,2,4,8}, tu, mu`: configures vector element width, LMUL, tail-undisturbed, mask-undisturbed policy.
- Unsigned greater-than comparisons: `vmsgtu.vx v8, v8, t5`.
- Signed greater-than comparisons: `vmsgt.vi v8, v8, 12`, `vmsgt.vx v8, v8, t5`.
- Unsigned less-than comparisons: `vmsltu.vv v8, v8, v8`, `vmsltu.vx v8, v8, t5`.
- Signed less-than comparisons: `vmslt.vv v8, v8, v8`, `vmslt.vx v8, v8, t5`.

The expected resource numbers show a clear pattern: `vsetvli` consistently contributes `1.00` in one scalar/configuration resource column, while vector comparison instructions contribute `1.00`, `2.00`, `4.00`, or `8.00` in a vector resource column depending on LMUL. Fractional LMULs and `m1` generally appear as `1.00`; `m2`, `m4`, and `m8` scale linearly.

Dependencies are test-harness oriented rather than runtime dependencies: this source depends on LLVM lit/FileCheck conventions, `llvm-mca` output formatting, RISC-V vector assembly parsing, and the Andes45 scheduling/resource model. The test is tightly coupled to exact text formatting and column alignment in `llvm-mca` output.

Integration role: this file acts as a regression test for ABI/binary-tooling-adjacent compiler infrastructure, specifically LLVM’s machine-code analysis model for RISC-V Vector instructions. It helps ensure instruction scheduling/resource accounting remains stable for comparison operations under different vector type configurations.

Risks:

- Very brittle `CHECK-NEXT` expectations: harmless formatting, column-order, or resource-name/output changes in `llvm-mca` can require large updates.
- The repeated matrix is easy to edit inconsistently; a single wrong LMUL/resource value could be hard to spot manually.
- Since this is chunk 2 of 2, the run lines, check prefixes, target CPU/features, and full resource header are not visible here; interpretation of exact columns depends on unavailable earlier content.

Study notes:

- Read each pair as “configure vector type with `vsetvli`, then verify resource pressure for one comparison instruction.”
- The main behavioral invariant visible here is LMUL-scaled cost for vector comparisons.
- Compare signed/unsigned and `.vv`/`.vx`/`.vi` forms to confirm they share the same modeled pressure pattern under the same SEW/LMUL.
