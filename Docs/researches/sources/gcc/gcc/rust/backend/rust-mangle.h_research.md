# Research: sources/gcc/gcc/rust/backend/rust-mangle.h

## Purpose
This header declares the Rust backend symbol mangling interface. It defines the `Mangler` façade, the supported mangling versions, and the two concrete backend entry points for legacy and v0 symbol generation.

## Important APIs/data structures
- `class Mangler`
  - `enum MangleVersion { LEGACY = 0, V0 = 1 }`: public mode values aligned with frontend option parsing.
  - `std::string mangle_item(Context*, const TyTy::BaseType*, const Resolver::CanonicalPath&) const`: public API used by code generation.
  - `static void set_mangling(int)`: converts an option integer into the internal `MangleVersion`.
  - `static MangleVersion version`: private process-global mode state.
- Free functions:
  - `legacy_mangle_item(...)`
  - `v0_mangle_item(...)`

## Control flow
The header itself contains only one tiny behavioral path:
1. `set_mangling(int)` casts the frontend option value to the internal enum.
2. The stored static mode is later consumed by `Mangler::mangle_item` in the implementation file.

## Dependencies
- `rust-system.h`
- `rust-tyty.h`
- Forward declaration of `Rust::Compile::Context`
- `Resolver::CanonicalPath` and `TyTy::BaseType` types from included headers

## Integration points
- Forms the ABI boundary between backend symbol consumers and concrete mangling implementations.
- Couples command-line option values directly to mangling-version enum values, as noted in the comment referencing `rust/lang.opt`.
- Keeps callers agnostic to the internal details of legacy vs v0 symbol construction.

## Risks
- `set_mangling` performs an unchecked cast from `int`, so invalid option values are representable until used.
- The header exposes both the façade (`Mangler`) and the raw backend functions, which can let callers bypass the central dispatcher.
- The static `version` design means mangling mode is global rather than per-context; that simplifies use but limits isolation.

## Test/build signals
- Compilation and linkage validate the interface contract with `rust-mangle.cc` and the two concrete mangling source files.
- Option parsing tests should ensure `LEGACY = 0` and `V0 = 1` stay aligned with external configuration values.
- Any signature drift would fail at compile/link time, making this header a strong build-time integration checkpoint.
