# Research: sources/gcc/gcc/rust/backend/rust-mangle-legacy.cc

## Purpose
This file implements the legacy Rust symbol mangling scheme for the GCC Rust backend. It converts canonical Rust item paths plus a type-derived fingerprint into an `_ZN...E`-style symbol compatible with Rust’s older mangling format.

## Important APIs/data structures
- Constants define the legacy encoding vocabulary:
  - `kLegacySymbolPrefix`, `kLegacySymbolDelim`
  - substitutions for generics, angle brackets, spaces, references, pointers, punctuation, and braces.
- `legacy_mangle_name(const std::string&)`: encodes a single textual segment into length-prefixed legacy form.
- `legacy_mangle_canonical_path(const Resolver::CanonicalPath&)`: concatenates mangled path segments.
- `legacy_hash(const std::string&)`: hashes `ty->mangle_string()` with `Hash::FNV128` and formats it as a legacy `h...` suffix.
- `legacy_mangle_item(const TyTy::BaseType*, const Resolver::CanonicalPath&)`: exported entry point that builds the final symbol.
- Unicode helpers:
  - `Utf8String::make_utf8_string`
  - `Codepoint`
  - non-ASCII characters encoded as `$u<hex>$`.

## Control flow
The mangling flow is straightforward and fully local:
1. `legacy_mangle_item` computes a fingerprint from the Rust type’s `mangle_string()`.
2. `legacy_hash` hashes that fingerprint and formats a short hexadecimal hash marker.
3. `legacy_mangle_canonical_path` walks the canonical path segments and delegates each textual segment to `legacy_mangle_name`.
4. `legacy_mangle_name` scans UTF-8 codepoints, replacing Rust-specific punctuation and path separators with the legacy escape vocabulary, while preserving ASCII directly and hex-escaping other Unicode.
5. The final result is `"_ZN" + mangled_path + mangled_hash + "E"`.

## Dependencies
- `rust-mangle.h` for the exported declaration.
- `fnv-hash.h` for `Hash::FNV128`.
- `rust-unicode.h` for UTF-8 decoding and codepoint iteration.
- `rust-diagnostics.h` and `rust-system.h` for assertions and utility macros.
- `Resolver::CanonicalPath` and `TyTy::BaseType` from the broader Rust frontend type/path system.

## Integration points
- Used by `Mangler::mangle_item` when the selected mangling mode is `LEGACY`.
- Consumes `Resolver::CanonicalPath` produced by name resolution and `TyTy::BaseType::mangle_string()` produced by the Rust type system, so symbol stability depends on both upstream representations.
- The emitted string feeds backend symbol names for functions and other compiled items.

## Risks
- The implementation intentionally diverges from rustc by using FNV-128 instead of sip128, with an in-file comment calling this a temporary expedient. That creates cross-toolchain symbol compatibility risk.
- `legacy_mangle_name` assumes `:` appears only in `::` pairs and asserts this, so malformed segment text would crash instead of degrade gracefully.
- The encoding logic is string-based and hand-maintained; any missed punctuation class or future Rust surface syntax addition could produce unstable or conflicting symbols.

## Test/build signals
- The file embeds multiple commented symbol examples that act as expected-output references for tests.
- Assertions around UTF-8 decoding and `::` pairing are the main failure signals during builds.
- Good regression coverage should include:
  - qualified paths like `<T as Trait>::item`
  - generics and nested generics
  - pointer/reference forms
  - non-ASCII identifiers
  - symbol stability across identical type/path inputs.
