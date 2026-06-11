## `sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/builtin-approximate-alias.c`

Purpose: codegen regression test for LASX approximate-operation intrinsic aliases exposed through `lasxintrin.h`. It verifies that the public alias names lower to the expected LoongArch LLVM intrinsics when both `+lasx` and `+frecipe` are enabled.

Important symbols/configuration:
- `RUN`: `%clang_cc1 -triple loongarch64 -target-feature +lasx -target-feature +frecipe -O2 -emit-llvm`
- Included dependency: `#include <lasxintrin.h>`
- Tested wrappers: `xvfrecipe_s`, `xvfrecipe_d`, `xvfrsqrte_s`, `xvfrsqrte_d`
- Alias intrinsics under test: `__lasx_xvfrecipe_s/d`, `__lasx_xvfrsqrte_s/d`
- `FileCheck` asserts calls to `@llvm.loongarch.lasx.xvfrecipe.s/.d` and `@llvm.loongarch.lasx.xvfrsqrte.s/.d`
- Checks also pin ABI details: `sret`, 32-byte alignment, load/store shape, and omnipotent-char TBAA metadata

Dependencies:
- LASX intrinsic header definitions
- Clang LoongArch builtin lowering
- LLVM intrinsic names for LASX approximate reciprocal and reciprocal-square-root estimate ops

Integration role:
- Sits at the header-to-builtin boundary: it proves the alias layer in `lasxintrin.h` maps to the same backend IR as native builtins.
- Complements direct-builtin coverage in `builtin-approximate.c`.

Risks:
- Auto-generated IR checks are brittle to harmless ABI/IR formatting changes.
- Validates lowering shape, not numerical behavior.
- Coverage is narrow: only four approximate instructions and only the enabled-feature path.

Study notes:
- The main distinction from the companion file is the source surface: alias macros/functions from the header rather than raw `__builtin_lasx_*`.
- The required `+frecipe` feature suggests these ops are gated beyond baseline LASX support.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/builtin-approximate.c`

Purpose: direct codegen regression test for LASX approximate builtins without going through `lasxintrin.h`. It checks frontend recognition and lowering of the raw `__builtin_lasx_*` entry points.

Important symbols/configuration:
- `RUN`: same `loongarch64`, `+lasx`, `+frecipe`, `-O2`, `-emit-llvm` pipeline as the alias test
- Local vector typedefs define the ABI surface explicitly:
  - `v8f32 __attribute__((vector_size(32), aligned(32)))`
  - `v4f64 __attribute__((vector_size(32), aligned(32)))`
- Tested builtins:
  - `__builtin_lasx_xvfrecipe_s/d`
  - `__builtin_lasx_xvfrsqrte_s/d`
- `FileCheck` expects the same LLVM intrinsics and the same load/call/store + `sret` ABI pattern as the alias test

Dependencies:
- Clang builtin definitions for LoongArch LASX
- LLVM LoongArch LASX intrinsics
- No header dependency; this isolates builtin lowering from header aliasing

Integration role:
- Validates the builtin frontend contract directly.
- Acts as the base case that the alias-based test should match.

Risks:
- Like the alias file, this is structural IR coverage only.
- The duplicated checks are intentional but can create update overhead when ABI or IR details change.
- Manual typedefs mean this file does not test the canonical public header types.

Study notes:
- Compare this with `builtin-approximate-alias.c` to separate failures in builtin lowering from failures in header alias exposure.
- The repeated TBAA checks show the test also cares about memory-access metadata stability, not just intrinsic selection.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/builtin-error.c`

Purpose: large negative test suite for LASX builtin semantic validation. It checks that Clang rejects unsupported target usage, non-constant immediates, and out-of-range immediates across a broad set of LASX builtins.

Important symbols/configuration:
- `RUN` lines:
  - `-verify` for inline `expected-error` diagnostics
  - separate `FEATURE_CHECK` compile without `+lasx`, piped to `FileCheck`, to confirm missing-feature diagnostics
- Vector typedef matrix:
  - Signed/unsigned integer vectors from 8-bit to 64-bit
  - Floating vectors `v8f32`, `v4f64`
  - Alternate low-alignment typedefs like `_b`, `_h`, `_w`, `_d`
- Common validation pattern in each function:
  - one call below minimum immediate
  - one call above maximum immediate
  - one call with non-constant `var`
- Builtin families covered in the visible file include:
  - shifts/rotates: `xvslli_*`, `xvsrai_*`, `xvsrli_*`, `xvrotri_*`
  - bit-immediate ops: `xvbitclri_*`, `xvbitseti_*`, `xvbitrevi_*`
  - arithmetic/compare immediates: `xvaddi_*`, `xvsubi_*`, `xvmaxi_*`, `xvmini_*`, `xvseqi_*`, `xvslti_*`, `xvslei_*`
  - saturation and narrowing/rounding shift families
  - lane extract/insert/replicate ops
  - memory ops with offset/index constraints: `xvld`, `xvst`, `xvstelm_*`, `xvldrepl_*`
  - float lane pick ops: `xvpickve_d_f`, `xvpickve_w_f`

Dependencies:
- Clang’s LoongArch LASX builtin tables and semantic range metadata
- `-verify` diagnostic harness
- `FileCheck` for the feature-gate diagnostic

Integration role:
- Regression net for frontend Sema rules rather than backend codegen.
- Encodes the immediate ranges that effectively document the builtin ABI/encoding constraints Clang must enforce before IR generation.

Risks:
- Very large and repetitive; easy to drift when builtin signatures or ranges change.
- A typo in an `expected-error` comment can invalidate intent silently if not exercised as expected.
- The file proves diagnostic presence, not diagnostic quality beyond the matched text.
- Visible typo risk: one comment near `xvmini_h` has an extra `}` in the expected text, which is worth treating carefully during future edits.

Study notes:
- The alternate alignment typedefs are defined here but not visibly exercised much; they likely exist to support broader signature coverage within the full test style.
- This file is best read as a catalog of immediate constraints by instruction family; the range values reflect encoding width and lane-count rules.
