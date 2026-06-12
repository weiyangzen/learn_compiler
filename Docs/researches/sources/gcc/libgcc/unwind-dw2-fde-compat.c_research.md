# Research: sources/gcc/libgcc/unwind-dw2-fde-compat.c

## Purpose
This file is the compatibility shim for `_Unwind_Find_FDE`, analogous to `unwind-compat.c` but specific to the FDE lookup API. It exists to preserve old symbol versions while handing the lookup to libunwind.

## Important APIs/Data Structures
- Exports `_Unwind_Find_FDE(void *pc, struct dwarf_eh_bases *bases)`.
- Uses `symver(_Unwind_Find_FDE, GCC_3.0)` from `unwind-compat.h`.
- Depends on `struct dwarf_eh_bases` and `fde` declarations from `unwind-dw2-fde.h`.

## Control Flow
- Under `USE_GAS_SYMVER && USE_LIBUNWIND_EXCEPTIONS`, the function body simply calls `__libunwind__Unwind_Find_FDE`.
- There is no local search logic or fallback path here.
- Outside that configuration, the file contributes nothing.

## Dependencies
- Requires libunwind to provide `__libunwind__Unwind_Find_FDE`.
- Includes `unwind.h`, `unwind-dw2-fde.h`, and `unwind-compat.h`.

## Integration Points
- Used only in shared/libunwind-integrated builds where symbol-version compatibility matters.
- Complements `unwind-compat.c`, which forwards the general `_Unwind_*` API surface.

## Risks
- The implementation as written does not explicitly return the delegated result, even though the function has non-void return type. If this is not optimized away or corrected elsewhere, it is a clear correctness and warning risk.
- Like the other compatibility shims, it disappears entirely if the preprocessor conditions are not met.

## Test/Build Signals
- Important signals are clean compilation with warnings enabled and symbol-version inspection showing `GCC_3.0`.
- A targeted runtime lookup test should confirm that `_Unwind_Find_FDE` returns the same result as the delegated libunwind entry point.
