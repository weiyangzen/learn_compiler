# Research: sources/gcc/gcc/inchash.h

## Purpose
`inchash.h` defines GCC's incremental hashing abstraction. It is meant for code that wants to hash a sequence of unrelated values into one hash without manually managing a raw buffer or a single monolithic serialization step.

## Important APIs/Data Structures
- Free helpers:
  - `iterative_hash_host_wide_int(HOST_WIDE_INT, hashval_t)`
  - `iterative_hash_hashval_t(hashval_t, hashval_t)`
- `namespace inchash { class hash }`
  - Constructor `hash(hashval_t seed = 0)` starts an incremental hash state.
  - `end()` returns the final accumulated hash.
  - Scalar adders: `add_int`, `add_hwi`, `add_ptr`, `add`, `merge_hash`, `merge`.
  - Structured adders:
    - `add_poly_int`
    - `add_poly_hwi`
    - `add_wide_int`
    - `add_real_value`
    - `add_object`
  - Boolean support:
    - `add_flag`
    - `commit_flag`
  - Order-insensitive helper: `add_commutative`.
- Internal state:
  - `hashval_t val` stores the rolling hash.
  - `unsigned bits` accumulates pending boolean flags before they are committed.
- `mix(a,b,c)` macro
  - Imported Jenkins-style mixing primitive used by the inline hash combiners.

## Control Flow
The class is mostly a thin wrapper over iterative hash combiners:
- Each `add_*` method converts a value into one or more primitive hash inputs and folds them into `val`.
- Aggregate helpers (`add_poly_*`, `add_wide_int`) iterate over element words and feed them in sequence.
- `add_flag` only shifts bits into the local `bits` accumulator; `commit_flag` is required to actually merge that accumulated flag word into `val`.
- `add_commutative` compares the finished hashes of two sub-hashes and merges them in sorted order so equivalent commutative expressions hash identically.

The inline helper `iterative_hash_host_wide_int` has width-dependent control flow. If `HOST_WIDE_INT` fits in `hashval_t`, it hashes directly; otherwise it splits the value across machine words, mixes chunks, and conditionally handles hosts wider than two `hashval_t` words.

## Dependencies
- Assumes GCC core scalar types such as `hashval_t`, `HOST_WIDE_INT`, `poly_int`, and `generic_wide_int`.
- Calls external `iterative_hash(const void *, size_t, hashval_t)` from GCC hashing support.
- Declares `add_real_value` out-of-line to avoid pulling `real.h` into the header.

## Integration Points
- Used as a convenience layer by code throughout GCC that wants reproducible structural hashes.
- Accepts GCC-specific numeric containers (`poly_int`, `generic_wide_int`), making it an IR-facing utility rather than a generic library hash.
- `add_commutative` is tailored to tree/RTL expression hashing use cases where operand order should not matter semantically.

## Risks
- Callers must remember to call `commit_flag`; otherwise queued boolean flags never affect the final hash.
- `add_object` hashes raw object bytes, which is only safe for trivially byte-stable objects; padding or pointer fields can make the hash process-sensitive.
- Hashes are structural, not semantic; equivalent objects with different internal normalization can hash differently.
- The `mix` macro is intentionally low-level and width-sensitive, so careless edits can create subtle platform-dependent changes.

## Test/Build Signals
- This header is mostly inline, so ABI/API mismatches usually appear as compile failures in downstream users.
- Hash-regression signals are indirect: cache misses, map lookup behavior changes, or changed memoization behavior in consumers.
- The presence of specialized helpers for `poly_int`, `wide_int`, and `real_value` suggests the expected build surface is broad; template or type-definition drift will surface quickly.
