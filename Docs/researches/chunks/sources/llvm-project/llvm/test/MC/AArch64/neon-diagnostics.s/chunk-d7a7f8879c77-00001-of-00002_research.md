## `sources/llvm-project/llvm/test/MC/AArch64/neon-diagnostics.s`

Partial view of a large LLVM MC negative test for AArch64 NEON/SIMD diagnostics. The file feeds deliberately invalid assembly to `llvm-mc` and checks stderr with `FileCheck`:

```
// RUN: not llvm-mc -triple aarch64-none-linux-gnu -mattr=+neon,+fprcvt < %s 2> %t
// RUN: FileCheck --check-prefix=CHECK-ERROR < %t %s
```

Purpose: validate that the AArch64 assembler rejects bad NEON/vector/scalar forms with expected diagnostics and caret locations. The test covers many instruction families: vector integer/floating arithmetic, logical ops, immediates, compares, shifts, narrowing/widening, lane forms, loads/stores, scalar SIMD ops, conversions, AES forms, and feature-gated FP16 cases.

Important configuration and symbols:
- Target is `aarch64-none-linux-gnu`.
- Enabled attributes are `+neon,+fprcvt`.
- `fullfp16` is intentionally not enabled; many `.h` floating-point vector forms are expected to fail with `instruction requires: fullfp16`.
- `CHECK-ERROR` is the active FileCheck prefix.
- The “symbols” are assembly mnemonics and operands rather than code declarations: e.g. `add`, `fadd`, `movi`, `fmla`, `sshll`, `ld1`, `st4`, `ins`, `smov`, `fcvtzs`, `frintn`, `aese`.

Dependencies:
- LLVM lit-style test runner semantics for `RUN:` lines.
- `llvm-mc` AArch64 parser/diagnostic behavior.
- `FileCheck` matching, including regex alternations such as `{{expected|immediate must be an}}`.
- AArch64 register/vector syntax validation, lane bounds, immediate ranges, and feature predicates.

Integration role: this is a regression test for the MC assembler frontend, especially operand-class matching and diagnostic stability. It does not test generated encodings or runtime behavior; it verifies parse/validation failure paths and error text.

Risks and maintenance notes:
- The test is highly brittle to diagnostic wording, caret-column changes, and parser recovery order.
- Some visible directives use `CHECK:ERROR` or plain `CHECK:` even though only `CHECK-ERROR` is configured, so those lines are not checked by this RUN line as written.
- There is a visible uncommented caret marker in the `st1 ... #24` post-index block; as source text, that can become an extra assembler error rather than a FileCheck expectation.
- Several sections intentionally rely on missing `fullfp16`; enabling that feature in the RUN line would invalidate many expected errors.
- This chunk is only part 1 of 2, so later checks or trailing context are unavailable here.

Study notes: read this file as a catalog of invalid AArch64 NEON operand shapes. The recurring patterns are mismatched vector lane counts/types, unsupported element widths, invalid lane indexes, immediate bounds, malformed register lists, bad post-index amounts, and aliases with reversed operands. For assembler work, it is useful for understanding which diagnostics LLVM currently promises for invalid SIMD syntax.
