# Research: sources/ccache/src/ccache/core/exceptions.hpp

## Purpose
`exceptions.hpp` defines the small exception hierarchy used by ccache core code to distinguish recoverable operational errors from fatal top-level failures while still sharing a common base type.

## Important APIs/data structures
- `class ErrorBase : public std::runtime_error`
- `class Error : public ErrorBase`
- `class Fatal : public ErrorBase`

## Control flow
- There is no runtime logic beyond type construction inherited from `std::runtime_error`.
- The intended control-flow contract is:
  - throw `core::Error` for errors callers may catch and handle;
  - throw `core::Fatal` for errors that should surface to the top-level message/exit path;
  - catch `core::ErrorBase` when the caller wants to handle both uniformly.

## Dependencies
- Includes `fmt/core.h`, standard exception/string headers, and a few unused general-purpose headers inherited from surrounding style.

## Integration points
- `ccache_main` catches `core::ErrorBase` and prints a uniform `ccache: error:` message.
- Most core modules throw `core::Error`; setup and environment/path failures often throw `core::Fatal`.
- Utility wrappers like `util::throw_on_error<core::Error>` depend on these types as policy hooks.

## Risks
- The hierarchy is intentionally minimal, so there is little typed context beyond the message string.
- Misclassifying a failure as `Error` vs `Fatal` changes whether ccache may fall back to the real compiler or abort earlier.

## Test/build signals
- Tests typically exercise these types indirectly through behavior of throwing code paths.
- Since the hierarchy is a foundational error contract, signature or inheritance changes would ripple broadly.
