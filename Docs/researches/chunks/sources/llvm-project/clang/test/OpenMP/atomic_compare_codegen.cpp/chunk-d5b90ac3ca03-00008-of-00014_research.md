## `sources/llvm-project/clang/test/OpenMP/atomic_compare_codegen.cpp`

This chunk is a partial view of a Clang OpenMP codegen test, expressed mostly as `FileCheck` expectations for LLVM IR under the `SIMD-ONLY0` check prefix. It validates how OpenMP `atomic compare`-style constructs are lowered for many scalar types and expression forms.

Important visible symbols and patterns:

- The chunk starts mid-function with generated IR for `unsigned long long`, `float`, and `double` variables such as `ULLX`, `ULLE`, `ULLD`, `FX`, `FE`, `DX`, and `DE`.
- A new checked function begins at `SIMD-ONLY0-LABEL: @bar(`.
- `@bar` allocates many scalar locals: signed/unsigned `char`, `short`, `int`, `long`, `long long`, plus `float` and `double`.
- Variable naming follows a test matrix convention: `X` target, `V` captured/previous value, `R` boolean result, `E` expected/compare value, `D` desired replacement value.
- Signed small integer comparisons use `sext` to `i32`; unsigned small integer comparisons use `zext` to `i32`.
- Integer min/max-like cases use `icmp sgt`, `icmp slt`, `icmp ugt`, `icmp ult`.
- Equality compare-and-update cases use `icmp eq`, sometimes storing the boolean result through `CR`/`UCR` after `zext i1` and `trunc` to `i8`.
- Floating-point cases use ordered comparisons: `fcmp ogt` and `fcmp olt`, then branch/phi or direct conditional-store forms.

Visible integration role: this file is a regression test for Clang’s OpenMP frontend and LLVM IR generation. The comments are not explanatory prose; they are the expected compiler output consumed by LLVM’s test runner/FileCheck. The test appears to exercise many equivalent source spellings of compare/update operations, ensuring Clang emits consistent control-flow and value-update IR.

Dependencies visible from the chunk:

- LLVM IR syntax: `alloca`, `load`, `store`, `icmp`, `fcmp`, `br`, `phi`, `ret`.
- LLVM FileCheck directives: `CHECK-NEXT`-style lines using the `SIMD-ONLY0` prefix and regex captures like `[[TMP123:%.*]]`.
- Clang OpenMP code generation behavior, especially for `atomic compare`.

Risks and maintenance notes:

- The test is highly brittle: exact block labels, temporary numbering, and instruction ordering are checked line-by-line.
- Because this is a partial chunk, the source OpenMP pragmas and `RUN:` lines are not visible; only expected IR can be studied here.
- The visible `alloca` variables are uninitialized in IR, which is normal for codegen-shape tests but would be suspicious in runtime logic.
- Floating comparisons deliberately use ordered predicates; changes involving NaN behavior would affect expected IR.
- Signedness is central: accidental `sext`/`zext` or signed/unsigned `icmp` changes would be caught by this test.
- The visible `SIMD-ONLY0` lowering uses ordinary loads, compares, branches, and stores in these sections, so changes that introduce different atomic IR forms would require updating expectations or test structure.

Study notes: read this chunk as a generated-code contract, not as hand-written algorithmic code. The main thing to track is the matrix of type signedness, comparison predicate, result-capture form, and whether the update is expressed via branch/store or conditional `phi` plus store.
