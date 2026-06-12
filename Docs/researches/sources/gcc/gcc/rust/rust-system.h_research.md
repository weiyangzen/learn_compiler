# Research: sources/gcc/gcc/rust/rust-system.h

## Purpose
Provides the Rust frontend's common GCC-facing umbrella include and shared utility macros/constants. It standardizes C++/system headers, GCC core headers, file-separator selection, assertion/unreachable behavior, and a few frontend-wide declarations.

## Important APIs/data structures
- Macro setup:
  - `INCLUDE_ALGORITHM`
  - `__STDC_FORMAT_MACROS`
  - `RUST_ATTRIBUTE_NORETURN`
  - `rust_assert(EXPR)`
  - `rust_unreachable()`
- Platform constant:
  - `constexpr static const char *file_separator`
- Declarations:
  - `extern void rust_preserve_from_gc(tree t);`
  - `extern const char *rust_localize_identifier(const char *ident);`

## Control flow
No runtime control flow is defined here. The file's role is to normalize the compilation environment before more specialized Rust frontend headers are included.

## Dependencies
- Includes many C++ STL headers before GCC's poisoned `system.h`, plus `config.h`, `system.h`, `ansidecl.h`, `coretypes.h`, `diagnostic-core.h`, and `intl.h`.
- Indirectly underpins nearly every Rust frontend translation unit.

## Integration points
- Used as a base include in diagnostics, session management, linemap, backend code, and object-export support.
- `rust_preserve_from_gc` and `rust_localize_identifier` are implemented in `rust-lang.cc`.
- `file_separator` is consumed by crate-name inference in session management.

## Risks
- Because it centralizes header ordering before GCC's poisoned macros, changes here can cascade into widespread build breakage.
- Duplicate includes and broad STL exposure increase convenience but also increase compile coupling.
- `rust_unreachable()` maps to `fancy_abort`, so unexpected control paths become ICEs rather than recoverable errors.

## Test/build signals
- No tests are present.
- Correctness is primarily build-time: this header must remain compatible with GCC's required include ordering and macro expectations.
