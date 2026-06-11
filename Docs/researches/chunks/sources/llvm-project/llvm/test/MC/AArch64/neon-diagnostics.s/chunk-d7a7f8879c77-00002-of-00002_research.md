## `sources/llvm-project/llvm/test/MC/AArch64/neon-diagnostics.s`

Partial view of an LLVM MC AArch64 assembler diagnostic test. This chunk is negative-test assembly: it intentionally feeds invalid NEON/crypto/scalar SIMD operands to the AArch64 assembler and checks exact diagnostics with FileCheck-style comments.

Purpose:
- Verifies operand validation and diagnostic locations for AArch64 NEON, crypto, table lookup, permutation, scalar by-element multiply, scalar duplicate, floating-point conversion, and floating-point absolute difference instructions.
- Ensures errors distinguish cases such as `invalid operand for instruction`, `too few operands for instruction`, `invalid vector kind qualifier`, `invalid number of vectors`, and invalid vector lane ranges.

Important symbols/configuration:
- Test directives are comments using `// CHECK:` and `// CHECK-ERROR:` prefixes.
- Uses FileCheck location variables such as `[[ @LINE-1 ]]` to assert line/column diagnostic positions.
- Instruction families covered in this chunk include:
  - Crypto: `aesd`, `aesmc`, `aesimc`, `sha1h`, `sha1su1`, `sha256su0`, `sha1c`, `sha1p`, `sha1m`, `sha1su0`, `sha256h`, `sha256h2`, `sha256su1`
  - Extract/permutation: `ext`, `uzp1`, `uzp2`, `zip1`, `zip2`, `trn1`, `trn2`
  - Scalar by-element FP/integer multiply forms: `fmul`, `fmulx`, `fmla`, `fmls`, `sqdmlal`, `sqdmlsl`, `sqdmull`, `sqdmulh`, `sqrdmulh`
  - Scalar/vector element movement: `dup`
  - Table lookup: `tbl`, `tbx`
  - Scalar conversions: `fcvtxn`, `fcvtas`, `fcvtau`, `fcvtms`, `fcvtmu`, `fcvtns`, `fcvtnu`, `fcvtps`, `fcvtpu`, `fcvtzs`, `fcvtzu`
  - Scalar FP arithmetic: `fabd`

Dependencies:
- Depends on LLVM’s AArch64 MC assembler/parser behavior and FileCheck matching.
- The assembly syntax depends on AArch64 SIMD/vector register forms such as `v0.8b`, `v1.4s`, scalar registers `s0`, `d0`, `h0`, `b0`, and lane selectors like `v10.s[4]`.

Integration role:
- Part of the LLVM test suite for `llvm/test/MC/AArch64`.
- Acts as regression coverage for assembler diagnostics, especially precise caret placement and operand-class rejection.
- ABI/binary-tooling relevance comes from validating the assembler frontend before invalid instructions can reach encoding/object emission.

Risks:
- Diagnostic text or caret-column changes in the assembler will break this test even if semantic rejection remains correct.
- The chunk includes duplicated “Permutation with 3 vectors” blocks for `uzp/zip/trn`; duplication may be intentional coverage or historical redundancy, but it increases maintenance cost.
- Some checks use generic lane-range text while others expect exact ranges such as `[0, 1]`; parser diagnostic normalization could affect only part of the file.

Study notes:
- This is not executable algorithmic code; it is specification-by-test for invalid AArch64 assembly forms.
- The main behavior to understand is operand typing: vector arrangement consistency, legal scalar/vector register classes, table-list vector counts, and lane index bounds.
- When changing AArch64 operand parsing, this file is useful for confirming that failures are reported at the operand that users need to fix, not merely that assembly fails.
