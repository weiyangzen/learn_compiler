# Research: sources/gcc/gcc/go/gofrontend/go-encode-id.h

## Purpose
- `go-encode-id.h` declares the small public interface for identifier and struct-tag mangling in the Go frontend. It exists so symbol emission code can depend on a stable API without knowing the encoding details.

## Important APIs/Data Structures
- `go_id_needs_encoding(const std::string& str)` reports whether an identifier contains characters that must be rewritten for assembler safety.
- `go_encode_id(const std::string& id)` returns the encoded symbol spelling.
- `go_decode_id(const std::string& id)` returns the original spelling when given a string produced by `go_encode_id`.
- `go_mangle_struct_tag(const std::string& tag)` provides a separate encoding path for struct tags embedded in type literals.

## Control Flow
- The intended usage sequence is predicate first, then encode only when necessary, although callers may safely encode unconditionally if they want canonical mangled output.
- Decode is the inverse path for tools or runtime-style consumers that need readable names from encoded symbols.
- Struct-tag mangling is explicitly separate because its escaping rules are driven by type-literal syntax rather than assembler identifier legality.

## Dependencies
- The header includes `backend.h`, which supplies core string and backend-related declarations used by the wider frontend environment.
- It relies on `std::string` and on the implementation in `go-encode-id.cc`.

## Integration Points
- Name emission paths for packages, functions, methods, and other symbols can use this API before interacting with the assembler or backend symbol table.
- Type descriptor and reflection-oriented encoding logic can call `go_mangle_struct_tag` when anonymous struct metadata must be serialized safely.

## Risks
- The header is intentionally minimal, so callers have to know which contexts require identifier encoding versus struct-tag mangling.
- `go_decode_id` implies reversibility, which creates a compatibility obligation on the implementation: changing the encoding grammar would affect every consumer that assumes round-trip stability.

## Test/Build Signals
- Signature stability is easy to validate at compile time because all users funnel through four straightforward declarations.
- Runtime confidence depends on round-trip tests and on integration tests that produce assembler-safe symbols for unusual identifiers.
- The presence of both encode and decode declarations is itself a maintenance signal that the encoding format is meant to be stable and externally consumed.
