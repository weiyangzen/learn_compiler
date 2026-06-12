# Research: sources/gcc/libatomic/fand_n.c
## Purpose
- Specializes the shared fetch-operation template for bitwise AND on sized atomic objects.

## Important APIs/Data Structures
- Defines `NAME and` and `OP(X,Y) ((X) & (Y))` before including `fop_n.c`.
- Inherits the generated `libat_fetch_and_N` and `libat_and_fetch_N` interfaces from the template.

## Control Flow
- Its effective runtime control flow is the one from `fop_n.c`: builtin fast path, exact-size CAS loop, subword word-CAS loop, and protected fallback.
- This wrapper's only direct logic is macro selection for the operation identity.

## Dependencies
- Depends on the template implementation in `fop_n.c` and the private runtime interfaces from `libatomic_i.h`.

## Integration Points
- Backs the exported `__atomic_fetch_and` and `__atomic_and_fetch` sized symbols.
- Shares implementation structure with the OR, XOR, NAND, add, and subtract wrappers.

## Risks
- For narrow subword operations, masking must preserve surrounding bits exactly or the AND operation will leak into neighbors.
- Capability mismatches between configure-time probes and actual target support force the slower fallback layers.

## Test/Build Signals
- Covered by the `test_fetch_and`, `test_and_fetch`, and `test_and` cases in `atomic-op-[1-5].c`.
