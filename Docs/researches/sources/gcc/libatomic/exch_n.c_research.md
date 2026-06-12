# Research: sources/gcc/libatomic/exch_n.c
## Purpose
- Implements the sized `__atomic_exchange_n` runtime entry points that swap a scalar atomic object with a new value and return the old value.

## Important APIs/Data Structures
- `SIZE(libat_exchange)` expands into per-width functions such as `libat_exchange_1`, `libat_exchange_4`, and so on.
- Uses `UTYPE`, `UWORD`, `WORDSIZE`, `MASK`, `INVERT_MASK`, `atomic_compare_exchange_n`, `atomic_compare_exchange_w`, and `protect_start`/`protect_end`.

## Control Flow
- Prefers a direct `__atomic_exchange_n` builtin when the target probe says that size is supported.
- Falls back to a CAS loop on the exact object type, then to a word-sized CAS loop that patches only the addressed subword for narrow objects.
- If neither CAS path is available, wraps a plain load/store swap inside the target protection primitive and surrounding barriers.

## Dependencies
- Depends on `libatomic_i.h` for type shaping, barrier helpers, alias export logic, and target capability macros.
- Depends on host configuration for exact-size or word-size CAS and for the protection primitive used by the final fallback.

## Integration Points
- Exported as the sized `__atomic_exchange_n` implementation and reused indirectly by `gexch.c` through `local_exchange_N`.
- Shares memory-order special-casing logic with the other sized operations.

## Risks
- The subword CAS path is alignment- and endianness-sensitive; a wrong `shift` or `mask` corrupts adjacent bytes.
- The fallback protection path serializes through external locks or interrupt masking and can be much slower than hardware atomics.
- Ordering semantics depend on the barrier helpers being consistent with the lock or CAS implementation.

## Test/Build Signals
- Enabled or disabled by `HAVE_ATOMIC_EXCHANGE_N` and `HAVE_ATOMIC_CAS_N` probes from configuration.
- Covered by the `atomic-exchange-[1-5].c` tests and indirectly by generic tests that call the exchange builtins.
