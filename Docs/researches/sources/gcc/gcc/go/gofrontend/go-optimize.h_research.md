# Research: sources/gcc/gcc/go/gofrontend/go-optimize.h

## Purpose
- `go-optimize.h` declares the frontend optimization-flag registry type used for `-fgo-optimize-XXX` options. It gives individual passes a uniform way to publish a named optimization toggle with a default state.

## Important APIs/Data Structures
- `class Go_optimize` stores a linked-list pointer `next_`, pass name `name_`, and mutable enable state `is_enabled_`.
- The constructor `Go_optimize(const char*, bool)` registers the optimization and captures its initial on/off state.
- `is_enabled() const` is the local query method used by optimization logic.
- `static bool enable_by_name(const char*, bool)` is the global lookup and mutation entry point.

## Control Flow
- A pass declares a `Go_optimize` instance with its option name and default.
- Registry construction occurs as those objects are initialized.
- Later, option-processing code calls `enable_by_name` to override defaults before the relevant frontend pass runs.

## Dependencies
- The header is intentionally lightweight and does not depend on AST or backend types.
- Its behavior is realized in `go-optimize.cc`, which also provides the C-facing wrapper used by the wider driver stack.

## Integration Points
- Any optimization pass in the Go frontend can depend on this interface without pulling in driver or command-line parsing details.
- This API complements `go-dump.h`: one controls transformation behavior, the other controls diagnostic dumping.

## Risks
- The API does not model ownership, uniqueness, or lifetime beyond constructor-based registration, so misuse with short-lived objects would create fragile global state.
- A linked-list registry means lookup cost grows linearly with the number of flags, which is acceptable here but still a design constraint.
- The comment typo around "optimizaiton" is harmless but signals that this API is simple infrastructure rather than a heavily curated user-facing layer.

## Test/Build Signals
- Compile-time validation is straightforward because users depend on one constructor, one query, and one static mutator.
- Runtime checks should confirm that default values persist until explicitly changed and that multiple calls to `enable_by_name` update live registry state as expected.
- There are no tests in the header; successful integration depends on actual passes honoring `is_enabled()`.
