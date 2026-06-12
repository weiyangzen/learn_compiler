# Research: sources/gcc/libatomic/fop_n.c
## Purpose
- Acts as the central code-generation template for sized read-modify-write atomic operations, producing both `fetch_op` and `op_fetch` variants for whichever operation wrapper includes it.

## Important APIs/Data Structures
- Requires the including file to define `NAME` and `OP(X,Y)`.
- Emits functions named through macros such as `SIZE(C2(libat_fetch_,NAME))` and `SIZE(C3(libat_,NAME,_fetch))`.
- Uses `atomic_compare_exchange_n`, `atomic_compare_exchange_w`, `pre_barrier`, `post_barrier`, `protect_start`, and `protect_end`.

## Control Flow
- Uses direct compiler builtins when `HAVE_ATOMIC_FETCH_OP` says the target supports that size.
- Otherwise performs an exact-size CAS retry loop, computing `t = OP(oldval, opval)` until the compare-exchange succeeds.
- For subword objects it retries on a word-sized CAS while masking the target byte range, and finally falls back to a protected non-lock-free update.

## Dependencies
- Depends heavily on `libatomic_i.h` for type generation, aliases, masks, and barriers.
- Depends on host CAS helpers or protection hooks supplied through `host-config.h`.

## Integration Points
- Included by `fadd_n.c`, `fsub_n.c`, `fand_n.c`, `fior_n.c`, `fxor_n.c`, and `fnand_n.c`.
- Its exported aliases become the public `__atomic_fetch_*` and `__atomic_*_fetch` runtime entry points.

## Risks
- This is a template multiplier: one mistake propagates across every arithmetic and bitwise read-modify-write operation and every supported width.
- The word-sized fallback is tricky around endianness, masking, and preserving unrelated bytes.
- The protected fallback gives correctness but can hide serious performance regressions on targets with incomplete probe coverage.

## Test/Build Signals
- Extensively covered by the `atomic-op-[1-5].c` tests across 1, 2, 4, 8, and 16-byte objects.
- Which branches compile depends on `HAVE_ATOMIC_FETCH_OP_*`, `HAVE_ATOMIC_CAS_*`, and target protection primitives.
