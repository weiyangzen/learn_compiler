# Research: sources/gcc/gcc/config/riscv/riscv_vector.h

## Purpose
This is GCC's public RISC-V RVV include file. It advertises vector-related intrinsic feature macros, derives composite vector-crypto capability macros, and delegates the actual declaration of RVV types and intrinsics to GCC through a pragma.

## Important APIs/Data Structures
- Base feature macros such as `__riscv_intrinsic_v`, `__riscv_intrinsic_zve32*`, `__riscv_intrinsic_zve64*`, `__riscv_intrinsic_zv*`, and vector-crypto subsets.
- Derived capability macros: `__riscv_intrinsic_zvkn`, `__riscv_intrinsic_zvknc`, `__riscv_intrinsic_zvkng`, `__riscv_intrinsic_zvks`, `__riscv_intrinsic_zvksc`, and `__riscv_intrinsic_zvksg`.
- `#pragma riscv intrinsic "vector"` is the central mechanism that injects RVV types and builtin declarations.

## Control Flow
- The file performs feature composition entirely through preprocessor logic.
- Once macros are established, the only operational step is emitting `#pragma riscv intrinsic "vector"` inside `extern "C"` guards.
- Like `riscv_th_vector.h`, runtime behavior is owned by GCC intrinsic lowering rather than the header itself.

## Dependencies
- Depends on GCC's pragma-based intrinsic generator for `"vector"`.
- Depends on backend support for all advertised RVV and vector-crypto intrinsic groups so that the pragma can materialize matching declarations.
- Includes `stdint.h` and `stddef.h` for scalar and size types commonly referenced by generated declarations.

## Integration Points
- This is the standard frontend entry point for RVV intrinsics and types.
- The feature macros are consumed by user code, tests, and potentially other headers such as `sifive_vector.h`.
- Vector-crypto composition here must remain aligned with backend builtin registration and architectural naming.

## Risks
- Overstating feature macros would expose APIs unavailable in the backend or hardware configuration.
- Because type/function declarations are compiler-generated, bugs can be indirect: this header may look correct while generated declarations drift.
- Composite vector-crypto macros are particularly sensitive because they encode policy about extension grouping.

## Test/Build Signals
- Header-compile and overload-resolution tests across multiple `-march` combinations are the main coverage.
- RVV execution/codegen tests validate that the pragma-generated declarations and backend lowering stay synchronized.
- Downstream regressions often surface first in any source that includes `<riscv_vector.h>`.
