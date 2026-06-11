## `sources/llvm-project/clang/test/OpenMP/atomic_compare_codegen.cpp`

Partial chunk of a Clang OpenMP codegen test containing `FileCheck` expectations for LLVM IR under the `SIMD-ONLY0` check prefix.

**Purpose:** validates generated IR for OpenMP atomic compare/capture-style operations across scalar types. The visible IR checks compare-and-update patterns for `float`, `double`, signed/unsigned `char`, and signed/unsigned `short`.

**Important symbols/configuration:** visible checked functions include `@cxevd`, `@ucxevd`, `@sxevd`, and the start of `@usxevd`. Local checked allocas model `x`, `v`, `e`, and `d` values, e.g. `CX/CV/CE/CD`, `UCX/UCV/UCE/UCD`, `SX/SV/SE/SD`. Floating-point sections use `fcmp ogt`, `fcmp olt`, and `fcmp oeq`; integer sections use `icmp sgt`, `icmp slt`, and `icmp eq` after C integer promotion.

**Dependencies:** this is test oracle text for LLVM IR, depending on Clang OpenMP codegen, LLVM IR syntax, and FileCheck directives such as `SIMD-ONLY0-LABEL`, `SIMD-ONLY0-NEXT`, and regex captures like `[[TMP0:%.*]]`.

**Integration role:** the file participates in Clang’s OpenMP regression suite. It asserts exact low-level lowering for atomic compare forms, including capture stores to `v`, updates to `x`, boolean compare result materialization through `zext i1 ... to i32`, and type promotion/truncation behavior for narrow integer types.

**Risks:** the checks are extremely verbose and order-sensitive because of heavy `-NEXT` usage. Benign IR changes, such as using `select` instead of branch/phi, changing promotion shape, altering temporary store placement, or adjusting alignment annotations, could break the test. The unsigned `char`/`short` sections visibly use `zext` before comparison, but the shown compare predicates are still signed-style `icmp sgt/slt`; full context is needed before judging whether that is intentional for the source expressions.

**Study notes:** floating-point compare code is branch/store based and uses ordered predicates, so NaN behavior is part of the checked lowering. Narrow signed integer paths use `sext` to `i32`, phi on promoted values, then `trunc` back to storage width. Unsigned narrow paths mirror the structure with `zext`. The repeated `x/e/d/v` pattern is the key to reading the test: compare `x` and `e`, either write `e` or `d` into `x`, and sometimes capture old/current `x` into `v`.
