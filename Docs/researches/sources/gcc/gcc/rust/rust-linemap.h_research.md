# Research: sources/gcc/gcc/rust/rust-linemap.h

## Purpose
Declares the `Linemap` abstraction that the Rust frontend uses for source-file entry/exit tracking and source-location rendering while relying on GCC's `location_t` infrastructure.

## Important APIs/data structures
- `class Linemap`
  - constructor enforcing singleton existence
  - destructor clearing singleton state
  - `void start_file(const char*, unsigned int)`
  - `void stop()`
  - `static std::string location_to_string(location_t)`
- Private/protected state:
  - `static Linemap *instance_`
  - `bool in_file_`

## Control flow
The header establishes a singleton-like lifecycle: construction asserts no other `Linemap` exists, later `start_file`/`stop` delimit file scopes, and `location_to_string` provides a static convenience path that does not require a caller-held instance. Comments indicate this abstraction is intentionally thin and may eventually be replaced for performance reasons.

## Dependencies
- Includes `rust-system.h` and `rust-location.h`.
- Relies on GCC `location_t` semantics and the backend implementation in `rust-linemap.cc`.

## Integration points
- Used by lexer/parser/session code to allocate and manage source locations.
- Used by diagnostics for human-readable location strings.
- `rust_get_linemap()` in the implementation is the expected constructor/factory path.

## Risks
- The singleton is enforced by assertion, not by private construction, so misuse is caught only at runtime.
- The design comment notes concern about virtual-call overhead in lexing loops, implying this abstraction may be a temporary compromise rather than a settled API.

## Test/build signals
- No tests are declared here.
- The singleton assertion provides a runtime sanity check during initialization.
