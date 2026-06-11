## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N3-sve-instructions.s`

This chunk is part of an LLVM `llvm-mca` regression test for AArch64 SVE instructions on the Neoverse N3 scheduling model. It is mostly `FileCheck` expected output, validating instruction throughput/latency/uop counts and detailed resource pressure attribution.

Important visible test content:
- `# CHECK-NEXT:` rows validate per-instruction summary values for many SVE instructions, including `uqinc*`, `uqshl`, `urshr`, `zip*`, `while*`, `wrffr`, loads, arithmetic, predicate operations, floating-point, crypto-like/vector ops, and system register accesses.
- The `Resources:` block defines the expected N3 resource names and indices:
  - `N3UnitB`, `N3UnitD`, `N3UnitL2`, `N3UnitL01`, `N3UnitM0`, `N3UnitM1`, `N3UnitS`, `N3UnitV0`, `N3UnitV1`.
- The `Resource pressure per iteration:` line expects aggregate pressure, notably high vector pressure on `[7]` and `[8]`, and significant load/store pressure on `[3.0]`, `[3.1]`, `[4]`, `[5]`.
- The `Resource pressure by instruction:` table maps individual instructions to expected unit pressure. Examples:
  - Most simple vector ALU ops use `N3UnitV0/V1` at `0.50/0.50`.
  - Scalar predicate/logical ops often use `N3UnitM0/M1`.
  - SVE scalar count/inc/dec forms distribute across `M0/M1/S` style resources at `0.25`.
  - Gather/scatter-like or vector-addressed loads combine load units with vector units.
  - Multi-vector loads such as `ld3*` and `ld4*` have much larger resource pressure.
  - Some moves such as `mov z0.d, z0.d` and `pfalse p15.b` appear as zero-resource/no-op expectations.

Dependencies and integration:
- Depends on LLVM’s AArch64 assembler/parser accepting the listed SVE syntax.
- Depends on `llvm-mca` producing stable textual reports.
- Depends on the Neoverse N3 scheduling model resource names, resource indices, latency, throughput, and pressure accounting.
- Depends on `FileCheck` exact line ordering via dense `CHECK-NEXT` assertions.

Risks:
- Very brittle to intentional scheduler-model changes: changing a latency, resource mapping, or resource name requires updating many expected lines.
- Brittle to output formatting changes in `llvm-mca`, especially column spacing, decimal precision, and resource table layout.
- Since this is a large generated-looking test, small omissions or ordering changes can be hard to review manually.
- The chunk is partial; RUN lines, target flags, and the actual assembly inputs before/after this region are not visible here.

Study notes:
- Treat this as a golden-output test for N3 SVE scheduling, not as executable algorithmic code.
- When debugging failures, compare the failing instruction row against the matching resource-pressure row; both may need synchronized updates.
- Resource indices matter as much as names because later tables use only indices.
- Load-family instructions are the most complex visible area because addressing mode changes alter both load-unit and vector-unit pressure.
