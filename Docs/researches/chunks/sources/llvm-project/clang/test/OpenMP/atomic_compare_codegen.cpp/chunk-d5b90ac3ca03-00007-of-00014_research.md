## `sources/llvm-project/clang/test/OpenMP/atomic_compare_codegen.cpp`

This chunk is a partial `FileCheck` expectation block for Clang OpenMP `atomic compare` code generation, specifically under the `SIMD-ONLY0` check prefix. The visible IR checks validate scalar compare-and-update lowering patterns over several integer categories: signed/unsigned `i32`, signed/unsigned `i64`, and later long-long-style symbolic slots.

Important visible symbols are FileCheck captures for local storage: `[[IX]]`, `[[IE]]`, `[[ID]]` for signed `i32`; `[[UIX]]`, `[[UIE]]`, `[[UID]]` for unsigned `i32`; `[[LX]]`, `[[LE]]`, `[[LD]]`; `[[ULX]]`, `[[ULE]]`, `[[ULD]]`; `[[LLX]]`, `[[LLE]]`, `[[LLD]]`; and `[[ULLX]]`, `[[ULLE]]`, `[[ULLD]]`. The expected IR repeatedly uses `load`, `icmp`, conditional `br`, `phi`, and `store`. Signed comparisons use `icmp sgt/slt`; unsigned comparisons use `icmp ugt/ult`; equality compare forms use `icmp eq`.

The chunk distinguishes two lowering shapes: ternary-like compare expressions emit `cond.true`, `cond.false`, `cond.end`, and a `phi` selecting either the candidate expression value or the existing value; statement-like forms emit `if.then` / `if.end` and conditionally store only in the taken branch. Equality cases compare `x` and `e`, then store `d` when equal, otherwise preserve `x`.

Dependencies are LLVM IR syntax, Clang’s OpenMP codegen test harness, and FileCheck prefix matching. The use of `ptr` indicates opaque-pointer LLVM IR. Alignment expectations are part of the ABI-sensitive surface here: visible `i32` accesses use `align 4`, while visible `i64` accesses use `align 8`.

Integration-wise, this is a regression oracle for exact emitted control flow and comparison signedness in OpenMP atomic-compare handling when compiled for the SIMD-only mode represented by `SIMD-ONLY0`. The main maintenance risk is brittleness: this block hard-codes thousands of SSA temp names and label suffixes, so benign IR reshaping, optimization-level changes, or FileCheck-generation churn can break it. The semantically important parts to preserve are comparison kind, selected/stored value, target slot, and alignment, not the numeric suffixes themselves.
