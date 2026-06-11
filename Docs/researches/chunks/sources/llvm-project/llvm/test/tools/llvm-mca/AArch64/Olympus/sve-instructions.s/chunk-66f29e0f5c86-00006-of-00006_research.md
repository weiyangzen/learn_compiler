## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Olympus/sve-instructions.s`

This chunk is the final portion of an LLVM `llvm-mca` test for AArch64 SVE instructions on the `Olympus` scheduling model. The visible content is entirely `FileCheck` expectation lines, using `# CHECK-NEXT:` to assert exact consecutive output from `llvm-mca`.

Purpose: it validates resource-pressure reporting for late-alphabet SVE instructions, including `whilels`, `whilelt`, `whilerw`, `whilewr`, `wrffr`, `xar`, `zip1`, and `zip2`.

Important symbols/configuration:
- `CHECK-NEXT` enforces strict ordering and exact formatting of expected output.
- Predicate-register forms such as `whilels p15.b, w0, wzr`, `wrffr p0.b`, `zip1 p15.s, p15.s, p15.s`.
- Vector-register forms such as `xar z31.d, z31.d, z30.d, #64` and `zip2 z31.s, z31.s, z31.s`.
- Resource-pressure values are embedded as fixed decimal columns:
  - Predicate operations commonly show `0.50 0.50` in two resource columns.
  - `wrffr` shows `1.00` in one resource column.
  - Vector operations like `xar`, `zip1`, and `zip2` show six repeated `0.17` values.

Dependencies and integration role:
- Depends on LLVM’s lit/FileCheck test infrastructure.
- Depends on `llvm-mca` output formatting and the AArch64 Olympus processor model.
- Integrates as a regression test for scheduling/resource modeling of SVE instructions, especially ensuring the modeled resource usage remains stable across LLVM changes.

Risks:
- Highly brittle formatting: spacing, column count, or decimal formatting changes in `llvm-mca` output will fail the test even if semantics are unchanged.
- Model updates for Olympus resources require synchronized edits to many expected lines.
- Because this is a partial chunk, the run lines, check prefixes, and instruction input body are not visible here; conclusions are limited to the expected-output table shown.

Study notes:
- This file is useful for learning how LLVM encodes microarchitectural expectations in tests: the assembly mnemonic is paired with expected resource distribution.
- Predicate SVE instructions and vector SVE instructions appear to map to different execution-resource groups.
- Boundary operands are intentionally represented: low/high predicate registers (`p0`, `p15`), low/high vector registers (`z0`, `z31`), zero registers (`wzr`, `xzr`), and immediate limits for `xar`.
