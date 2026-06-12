# Research: sources/gcc/gcc/d/dmd/root/optional.h

## Purpose
Declares a minimal `Optional<T>` container used where front-end code needs an explicit present/empty value without external library dependencies.

## Important APIs/data structures
`Optional<T>` stores a `value` and `d_bool present`. APIs are constructor `Optional(T)`, static `create`, predicates `isPresent` and `isEmpty`, accessor `get`, and `hasValue`.

## Control flow
This is a simple value wrapper: callers either create a present value or treat the object as empty, then branch on presence before reading the payload.

## Dependencies
Depends on `dcompat.h` for `d_bool`.

## Integration points
Provides a lightweight utility alternative to standard-library optionals in the front-end support layer, keeping ABI and dependency surface small.

## Risks
The interface is intentionally minimal, so misuse of `get` on an empty optional must be prevented by callers. There is no visible support here for move semantics or complex lifetime management.

## Test/build signals
Signals are straightforward: correct present/empty branching and expected value retrieval in calling code.
