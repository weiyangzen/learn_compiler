# Research: sources/cmake/Tests/CMakeLib/testCMExtMemory.cxx

## Purpose
Checks reference-cast helpers from `cmext/memory` across unique pointers, shared pointers, and a custom wrapper type.

## Important APIs/Data Structures
- `cm::static_reference_cast` and `cm::dynamic_reference_cast`.
- Polymorphic `Base`/`Derived`.
- Custom `Wrapper<T>` that exposes `get()`.

## Control Flow
- Allocates `Derived` objects behind `Base`-typed wrappers.
- Applies both cast helpers to `std::unique_ptr<Base>`, `std::shared_ptr<Base>`, and `Wrapper<Base>`.
- Calls `Derived::method()` after each cast to confirm reference access works.
- `testCMExtMemory()` returns `0` on success and `1` if the helper section fails.

## Dependencies
- Includes `<cmext/memory>` and standard smart-pointer headers.

## Integration Points
- Documents that the casting helpers are intended to work beyond standard library pointer types as long as a wrapper exposes pointer semantics.

## Risks
- The test only covers successful casts; failure behavior for incorrect dynamic types is not exercised here.
- `Wrapper<T>` owns raw pointers manually, so it is purely a test scaffold rather than production-grade lifetime management.

## Test/Build Signals
- Aggregated under `CMakeLibTests`.
- Emits a section banner to the log before exercising the cast helpers.
