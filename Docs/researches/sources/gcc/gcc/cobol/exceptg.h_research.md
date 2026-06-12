# Research: sources/gcc/gcc/cobol/exceptg.h

## Purpose
`exceptg.h` declares the exception-handling interfaces that the GCC COBOL compilation side needs but the runtime library side does not. It is the shared declaration surface between the parser, exception-state manager, and declarative code generator.

## Important APIs/Data Structures
- `ec_type_str` and `ec_type_disposition` expose exception metadata lookups.
- `declarative_runtime_match` is the code-generation entry point for USE declaratives.
- `ec_implemented` masks off the implementation-status bit from an `ec_disposition_t`.
- `exception_turn_t` stores pending `>>TURN` state:
  - `ec_filemap_t exceptions` maps an exception type to an optional file list.
  - `enabled` and `location` capture the requested mode.
  - `add_exception`, `enable`, `clear`, and `exception_files()` manage the aggregate request.
- `apply_cdf_turn` commits an `exception_turn_t` to the active exception set.

## Control Flow
The header itself only defines lightweight inline behavior. `exception_turn_t::add_exception` validates implementation status, warns on unimplemented exceptions, prevents duplicate insertion, and stores the file list. The real state transition occurs later when parser code calls `apply_cdf_turn`.

## Dependencies
This header depends on exception enums and descriptors from `libgcobol`, COBOL declarative types, standard `list`/`map` containers, and diagnostic helpers like `cbl_unimplementedw`.

## Integration Points
`cdf.y` uses `exception_turn_t` while parsing `>>TURN` directives, and `except.cc` provides the definitions that apply those directives and generate declarative dispatch code. This header is therefore the parser-to-exception-engine contract.

## Risks
The abstraction is intentionally small but highly stateful. Duplicate exception insertion is silently rejected, and the "implemented vs. known" distinction is encoded in bit-level disposition handling, which is easy to misuse if new exception metadata conventions are introduced.

## Test/Build Signals
Signals include parser acceptance of exception names and file lists, correct warnings for unimplemented exceptions, and successful linking against the implementations in `except.cc`. Runtime behavior depends on the application path rather than this header, but parser-side tests should catch interface drift quickly.
