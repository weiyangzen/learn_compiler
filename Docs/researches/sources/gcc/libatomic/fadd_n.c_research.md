# Research: sources/gcc/libatomic/fadd_n.c
## Purpose
- Specializes the generic fetch-operation template for atomic addition, emitting both `fetch_add` and `add_fetch` sized entry points.

## Important APIs/Data Structures
- Defines `NAME add` and `OP(X,Y) ((X) + (Y))` before including `fop_n.c`.
- Remaps `HAVE_ATOMIC_FETCH_OP_*` to `HAVE_ATOMIC_FETCH_ADD_*` so targets with add-only support still take the builtin fast path.

## Control Flow
- Performs no standalone runtime logic; its control flow is the macro setup that changes how `fop_n.c` instantiates functions.
- The additive specialization inherits the same builtin, CAS-loop, word-CAS, and lock-protected fallbacks as the shared template.

## Dependencies
- Depends on `libatomic_i.h` and the `fop_n.c` template body.
- Depends on configure-time per-size `HAVE_ATOMIC_FETCH_ADD_*` and `HAVE_ATOMIC_FETCH_OP_*` probes.

## Integration Points
- Produces the sized implementations behind `__atomic_fetch_add_n` and `__atomic_add_fetch_n`.
- Its explicit add probe remapping makes it the one arithmetic specialization that can bypass the generic fetch-op capability bit.

## Risks
- The remapping logic must stay in sync with configuration symbols or addition could miss a fast path that other ops do not have.
- Arithmetic wraparound is intentional for the unsigned internal type; consumers must rely on ABI expectations, not signed-language overflow rules.

## Test/Build Signals
- The generated functions are exercised by the `atomic-op-[1-5].c` tests.
- Whether builtin expansion is used is visible in compile-time `HAVE_ATOMIC_FETCH_ADD_*` results.
