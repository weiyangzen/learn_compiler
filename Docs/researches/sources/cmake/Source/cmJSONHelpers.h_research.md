# Research: sources/cmake/Source/cmJSONHelpers.h

## Purpose
Declares the template-based JSON schema helper framework used across CMake to validate and decode JsonCpp values into C++ objects, vectors, maps, optionals, and checked scalar fields.

## Important APIs/Data Structures
- `cmJSONHelper<T>` is the core callable signature: `(T&, Json::Value const*, cmJSONState*) -> bool`.
- Namespace `JsonErrors` defines reusable error-generator types and object-error categories.
- `cmJSONHelperBuilder::Object<T>` models object schemas with `Bind(...)` methods for members, optional members, constants, and private callbacks.
- Builder helpers cover `String`, `Int`, `UInt`, `Bool`, `Vector`, `Map`, `FilteredObject`, `Optional`, `Required`, and `Checked`.

## Control Flow
Callers compose helpers declaratively. At parse time, an `Object<T>` walks expected members, pushes keys onto `cmJSONState`, validates required/missing/extra fields, and invokes bound member functions. Container helpers recurse through arrays/maps and can filter keys or items before appending results.

## Dependencies
Depends on `cmJSONState.h`, `cmStringAlgorithms.h`, JsonCpp, `cm::optional`, and `cm::string_view`.

## Integration Points
This header is shared infrastructure for all structured JSON parsing in the listed subset. `cmInstrumentationQuery` is the most obvious consumer here.

## Risks
The framework is heavily template- and callback-driven, so misuse can produce confusing compile errors or subtle runtime behavior. `AllowExtra`, required-field handling, and C++14/C++17 filter differences are important semantic switches.

## Test/Build Signals
Good tests include required/optional object fields, extra-field rejection, vector/map filtering, `Optional` reset behavior, and `Checked` predicate failures.
