# Research: sources/gcc/libatomic/fior_n.c
## Purpose
- Specializes the shared fetch-operation template for bitwise OR on sized atomic objects.

## Important APIs/Data Structures
- Defines `NAME or` and `OP(X,Y) ((X) | (Y))`, then includes `fop_n.c`.
- Generates both `fetch_or` and `or_fetch` sized implementations through the template.

## Control Flow
- Delegates all runtime behavior to `fop_n.c`, which chooses between builtin, exact-size CAS, subword CAS, and protected fallback paths.
- This file's only local decision is the operation identity used inside the template.

## Dependencies
- Depends on `fop_n.c`, `libatomic_i.h`, and the configure-generated atomic capability macros.

## Integration Points
- Serves the exported `__atomic_fetch_or` and `__atomic_or_fetch` family for all supported integer widths.

## Risks
- Shared template bugs affect this operation exactly as they affect the other fetch-op wrappers.
- Incorrect subword masking would be especially visible for OR because it tends to accumulate bits into neighboring fields.

## Test/Build Signals
- Verified by the OR-specific sections of `atomic-op-[1-5].c`.
