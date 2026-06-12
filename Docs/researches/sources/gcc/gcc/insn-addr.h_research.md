# Research: sources/gcc/gcc/insn-addr.h

## Purpose
`insn-addr.h` provides the lightweight storage API for GCC's `INSN_ADDRESSES` mechanism: a side vector mapping instruction UIDs to computed addresses during RTL processing. It is a small header-only layer around a global `vec<int>` plus macros that preserve legacy call patterns.

## Important APIs/data structures
- Global storage declarations: `vec<int> insn_addresses_` and `int insn_current_address`.
- Access macro: `INSN_ADDRESSES(id)` indexes the backing vector by instruction UID.
- Lifetime macros: `INSN_ADDRESSES_ALLOC(size)`, `INSN_ADDRESSES_FREE()`, `INSN_ADDRESSES_SET_P()`, `INSN_ADDRESSES_SIZE()`.
- Mutation helper: inline `insn_addresses_new (rtx_insn *insn, int insn_addr)` grows the vector if needed and records an address at `INSN_UID(insn)`.
- Compatibility macro: `INSN_ADDRESSES_NEW(insn, addr)` forwards to the inline helper.

## Control flow
- A client allocates the vector with `INSN_ADDRESSES_ALLOC(size)` before address assignment begins.
- As RTL instructions are assigned addresses, callers invoke `INSN_ADDRESSES_NEW`, which extracts the instruction UID, checks that the backing vector exists, expands it on demand with `safe_grow`, clears the new tail region with `memset`, and writes the address into the UID slot.
- Consumers later read addresses through `INSN_ADDRESSES(uid)` or query capacity with `INSN_ADDRESSES_SIZE()`.
- When the pass no longer needs the table, it releases ownership with `INSN_ADDRESSES_FREE()`.

## Dependencies
- Depends on GCC's `vec<int>` container API for allocation, growth, address access, existence checks, and release.
- Depends on RTL instruction types and helpers such as `rtx_insn` and `INSN_UID`.
- Relies on `memset` semantics to zero-initialize freshly grown integer slots.

## Integration points
- RTL layout, shortening, assembly output, or debug-emission passes that need stable per-instruction address lookup can include this header and share the global side table.
- The macro names preserve older GCC idioms, allowing existing code to read like a property table even though the implementation is a `vec<int>`.
- `insn_current_address` is declared alongside the table, indicating the surrounding passes track a moving current address while populating the vector.

## Risks
- The entire mechanism is keyed by instruction UID, so stale or unexpectedly large UIDs can force repeated growth or create sparse tables.
- `INSN_ADDRESSES_ALLOC` both `safe_grow_cleared`s and then `memset`s the full storage, which is redundant but intentional; modifying this without auditing callers could change initialization assumptions.
- `insn_addresses_new` silently does nothing if the table has not been allocated, so misuse may fail by omission rather than immediately.
- The globals make the facility phase-global rather than encapsulated, so concurrent or nested users would need external coordination.

## Test/build signals
- There are no local tests in this header; confidence comes from integration in RTL passes that consume `INSN_ADDRESSES`.
- The header is deliberately tiny and inline-heavy, suggesting it is expected to be compiled into many RTL consumers without a separate implementation unit.
- Safe-growth APIs and zeroing behavior are the key invariants to preserve if this facility is changed.
