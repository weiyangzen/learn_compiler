## `sources/llvm-project/clang/test/OpenMP/atomic_compare_codegen.cpp`

This chunk is a partial FileCheck expectation block for Clang OpenMP atomic compare code generation. The visible content is not C++ source logic itself; it is expected LLVM IR embedded in comments under the `SIMD-ONLY0` check prefix.

Purpose: validate that generated IR for OpenMP compare-style atomic updates uses the expected load/compare/branch/phi/store shapes across small integer scalar types. The chunk covers repeated compare-and-update patterns for signed and unsigned `char`-sized, `short`-sized, and `int`-sized variables.

Important visible symbols/configuration:
- Check prefix: `SIMD-ONLY0`, with strict `-NEXT` sequencing.
- Value placeholders include `[[CX]]`, `[[CE]]`, `[[CD]]`, `[[UCX]]`, `[[UCE]]`, `[[UCD]]`, `[[SX]]`, `[[SE]]`, `[[SD]]`, `[[USX]]`, `[[USE]]`, `[[USD]]`, `[[IX]]`, `[[IE]]`, `[[ID]]`, `[[UIX]]`, `[[UIE]]`, `[[UID]]`.
- IR temporaries follow FileCheck wildcard captures such as `[[TMP...]]`, `[[CONV...]]`, `[[CMP...]]`, `[[COND...]]`.
- Control-flow labels include `cond.true*`, `cond.false*`, `cond.end*`, `if.then*`, and `if.end*`.
- Core LLVM IR operations: `load`, `store`, `sext`, `zext`, `trunc`, `icmp`, `br`, and `phi`.
- Alignment expectations are explicit: `i8` uses `align 1`, `i16` uses `align 2`, `i32` uses `align 4`.

Dependencies and integration role: this is part of Clang’s regression test suite and depends on LLVM FileCheck matching generated IR exactly. It integrates with OpenMP codegen testing by pinning the emitted IR shape for atomic compare constructs under a SIMD-only configuration.

Notable codegen behavior visible here:
- Signed `i8`/`i16` values are loaded, sign-extended to `i32`, compared with signed predicates, then truncated back before storing.
- Unsigned `i8`/`i16` values are zero-extended to `i32`; the visible comparisons often use signed `sgt`/`slt`, which is equivalent after zero-extension into nonnegative `i32`.
- Unsigned `i32` comparisons use explicit `icmp ugt`/`icmp ult`.
- Equality-based compare-update forms load a destination value such as `CD`, `UCD`, `SD`, `USD`, `ID`, or `UID` only on the matching branch, then store either via a `phi` result or inside an `if.then` block.

Risks:
- The test is highly brittle because it checks exact basic-block order, temporary flow, and instruction adjacency.
- Any legitimate IR simplification, branch-to-select transformation, or atomic lowering refactor could require broad updates.
- The repeated near-identical patterns make manual edits error-prone, especially around signedness, extension kind, truncation, and alignment.

Study notes:
- Read this chunk as a generated-code contract, not as hand-written implementation logic.
- The repeated sequence pattern is: load `x` and expression value, extend if needed, compare, branch, choose replacement via `phi` or conditional store, then store back to `x`.
- When reviewing failures in this area, first check whether the semantic predicate changed (`sgt`/`slt` vs `ugt`/`ult`), then whether type extension/truncation and store alignment still match the source scalar type.
