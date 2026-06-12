# Research: sources/gcc/libatomic/fxor_n.c
## Purpose
- Specializes the fetch-operation template for bitwise XOR on sized atomic objects.

## Important APIs/Data Structures
- Defines `NAME xor` and `OP(X,Y) ((X) ^ (Y))` before including `fop_n.c`.
- Produces the `fetch_xor` and `xor_fetch` runtime implementations.

## Control Flow
- Inherits the normal `fop_n.c` execution order: builtin path, exact CAS loop, subword word-CAS loop, protected fallback.
- The XOR semantics are injected solely by the macro specialization.

## Dependencies
- Depends on `fop_n.c`, `libatomic_i.h`, and target capability macros generated at configure time.

## Integration Points
- Provides the XOR portion of the public libatomic ABI for sized read-modify-write operations.

## Risks
- XOR-based tests are good at catching stale-value versus new-value return bugs, so regressions here often indicate deeper template issues.
- Narrow-object updates rely on precise masking to avoid toggling unrelated bits in the containing word.

## Test/Build Signals
- Covered by `test_fetch_xor`, `test_xor_fetch`, and `test_xor` in `atomic-op-[1-5].c`.
