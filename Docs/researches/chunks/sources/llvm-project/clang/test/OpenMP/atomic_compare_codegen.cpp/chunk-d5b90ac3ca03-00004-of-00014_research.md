## `sources/llvm-project/clang/test/OpenMP/atomic_compare_codegen.cpp`

This chunk is a `FileCheck` expectation block for Clang’s OpenMP atomic codegen. It verifies that OpenMP atomic compare/capture style operations lower to the expected LLVM IR primitives across many scalar types and memory-order variants.

- Purpose: validate IR lowering for atomic max/min and compare-exchange patterns, especially capture forms that return the previous value or success flag.
- Important symbols:
  - `atomicrmw`: used for direct max/min lowering via `max`, `min`, `umax`, `umin`, `fmax`, `fmin`.
  - `cmpxchg`: used for compare/update forms and compare-capture flows.
  - `@__kmpc_flush`: emitted around stronger OpenMP memory-order cases visible here.
  - Placeholder operands like `[[LX]]`, `[[ULX]]`, `[[LLX]]`, `[[FX]]`, `[[DX]]` are target storage locations; `[[LE]]`/`[[LLE]]`/`[[FE]]`/`[[DE]]` are expected values; `[[LD]]`/`[[FD]]`/`[[DD]]` are desired replacements; `[[LV]]`/`[[FV]]`/`[[DV]]` capture returned old values; `[[LR]]`/`[[IR]]` capture success flags.
  - Control-flow labels such as `*.atomic.cont*` and `*.atomic.exit*` check compare-capture branching on `cmpxchg` success.
- Visible type coverage:
  - Signed/unsigned 64-bit integer families using `max/min` vs `umax/umin`.
  - `float` and `double` using `fmax/fmin`.
  - Floating compare-exchange is bitcast through `i32`/`i64` before `cmpxchg`, then bitcast back.
- Memory-order coverage visible in this chunk:
  - `monotonic`
  - `acquire`
  - `release`
  - `acq_rel` with `acquire` failure order on `cmpxchg`
  - `seq_cst`
- Integration role: this is compiler regression coverage, not runtime code. It locks down Clang-to-LLVM IR translation details for OpenMP atomic semantics and exercises interaction with LLVM atomic instructions plus OpenMP runtime flush calls.
- Dependencies visible from the chunk:
  - LLVM IR atomic ops and `cmpxchg` semantics.
  - `FileCheck` naming/capture patterns.
  - OpenMP runtime symbol `__kmpc_flush`.
- Risks:
  - High maintenance burden from extreme repetition across types and orders.
  - Tests are tightly coupled to exact IR structure, including flush placement and compare-capture CFG shape.
  - Floating-point compare-exchange relies on bitwise equality via integer bitcasts, which is subtle for NaNs and signed zero; this is likely intentional but easy to regress.
  - Because this chunk is partial and ends mid-check, local reasoning should avoid assuming complete function/file structure.
- Study notes:
  - The core pattern repeats by type: direct `atomicrmw` for min/max, `cmpxchg` for explicit compare/update, then variants that either store old value, select expected-vs-observed result, or materialize success as integer via `zext`/`sext`.
  - Signed integer paths use `icmp sgt/slt`; unsigned paths use `icmp ugt/ult`; floating paths use `fcmp ogt/olt`.
  - Flush calls appear after stronger ordering cases, making flush placement a key behavior under test.
