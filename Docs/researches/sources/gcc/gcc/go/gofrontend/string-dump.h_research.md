# Research: sources/gcc/gcc/go/gofrontend/string-dump.h

## Purpose

`string-dump.h` defines a minimal abstract output interface for components that need to emit textual data without depending on a specific sink. The header comment says it is used for exporting and dumping objects, so it acts as a small polymorphic abstraction for string-based serialization or diagnostic output.

## Important APIs/Data Structures

- `String_dump`
  - Pure abstract class with two required operations:
    - `write_string(const std::string& s)`: writes a C++ string object.
    - `write_c_string(const char*)`: writes a formatted C string.
  - No data members, constructors, or helper methods are declared here; the class is purely an interface contract.

## Control Flow

- Callers hold or receive a `String_dump` implementation and emit text through the two virtual methods.
- Concrete subclasses are responsible for deciding where output goes, such as an export buffer, debug sink, or object dumper.
- The split between `std::string` and `const char*` methods suggests callers may use either prebuilt string values or formatting-style C-string paths without converting everything to one representation first.

## Dependencies

- The interface uses `std::string`, so compilation depends on standard string support being available through surrounding includes or translation-unit include order.
- No project headers are included directly in this file, which keeps coupling low and makes the interface easy to reuse.

## Integration Points

- Export pipeline
  - The file comment explicitly names exporting as a use case, so object/function/body serialization code can target this interface rather than a specific buffer type.

- Dumping/debug tooling
  - The same comment names dumping objects, indicating AST/object inspection code can share the abstraction with export code.

- Implementor boundary
  - Any subsystem that wants to receive textual frontend output can provide a `String_dump` subclass and become a sink without changing producer code.

## Risks

- Extremely small contract
  - The interface does not define ownership, buffering, encoding, error handling, or flushing semantics. Those behaviors must be inferred from implementations, which can lead to inconsistent sinks.

- Include-order fragility
  - Because the header uses `std::string` but does not include `<string>`, successful compilation depends on earlier includes providing it.

- Formatting ambiguity
  - The comment on `write_c_string` mentions formatted C strings, but the method only accepts `const char*`. Formatting responsibilities therefore live outside the interface and may vary by caller.

## Test/Build Signals

- Build-time signal
  - Any translation unit including this header must already have `std::string` visible or compile will fail.
  - Any concrete subclass must implement both pure virtual methods.

- Behavioral signal
  - Export/dump tests should verify that both string pathways produce equivalent output when given the same logical content.
  - Integration tests around exporters or object dumpers should confirm sink implementations preserve ordering and formatting, since the interface itself provides no stronger guarantees.
