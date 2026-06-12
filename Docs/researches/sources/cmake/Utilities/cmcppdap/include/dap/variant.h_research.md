# Research: sources/cmake/Utilities/cmcppdap/include/dap/variant.h

## Purpose
This header implements `dap::variant`, a restricted type-safe union built on top of `dap::any`. It predates or intentionally avoids `std::variant`, while preserving runtime reflection compatibility with the rest of the library.

## Important APIs/Data Structures
- `detail::TypeIsIn<T, ...>`: compile-time membership check.
- `template <typename T0, typename... Types> class variant`
  - default constructor initializes to `T0()`
  - templated constructor and assignment enforce accepted member types with `static_assert`
  - `get<T>()`, `is<T>()`, and `accepts<T>()`
- Internal storage is a single `dap::any value`.

## Control Flow
1. Construction/assignment validates the requested type at compile time.
2. Runtime storage is delegated to `dap::any`.
3. Serialization helpers in `serialization.h` forward variant encode/decode through the wrapped `any`.

## Dependencies
- Local: `any.h`
- Standard traits support arrives transitively through `any.h` and users.

## Integration Points
- `protocol.h` uses variants for fields that can legally carry multiple DAP wire types.
- `serialization.h` relies on friendship to read/write the underlying `any`.
- `typeof.h` provides the type metadata specialization for `variant<...>`.

## Risks
- Unlike `std::variant`, this implementation does not track a closed discriminant separate from `any`; correctness depends on `any`'s stored `TypeInfo`.
- `get<T>()` asserts through `any` on type mismatch, so invalid runtime assumptions fail hard in debug-oriented ways.

## Test/Build Signals
- There is no dedicated `variant` test in the listed subset.
- Indirect validation comes from protocol types and serializer tests that use `optional<variant<...>>` fields and custom `any` handling.
