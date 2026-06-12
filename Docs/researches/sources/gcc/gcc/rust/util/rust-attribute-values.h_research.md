# Research: sources/gcc/gcc/rust/util/rust-attribute-values.h

## Purpose
This header centralizes string constants for built-in and compiler-recognized Rust attributes so the frontend can avoid duplicating raw attribute spellings.

## Important APIs/data structures
- `Rust::Values::Attributes` is a constants-only class whose `static constexpr auto &` members name attribute strings such as `INLINE`, `CFG`, `LANG`, `NO_MANGLE`, `PROC_MACRO`, `TARGET_FEATURE`, `RUSTC_DIAGNOSTIC_ITEM`, `TEST`, and many others.
- The file groups both stable user-facing attributes and compiler-reserved `rustc_*` attributes in one place.

## Control flow
- There is no runtime control flow; the header exists as a compile-time constant table.
- Comments document policy boundaries, for example where attributes are reserved behind `#![feature(rustc_attrs)]`.

## Dependencies
- No includes are needed because the class only exposes string literals.

## Integration points
- Used directly by `rust-attributes.cc` to seed builtin attribute definitions and outer-attribute validation.
- Likely shared by parsing, semantic checks, macro handling, and code generation when they compare attribute paths against known compiler attribute names.

## Risks
- Duplicate or stale constants can drift from real Rust behavior if the attribute set changes and this table is not updated.
- Because the constants are plain string literals, the compiler cannot enforce one-to-one coverage with attribute handling code.

## Test/build signals
- There is no executable code or selftest section here.
- The strongest build signal is successful compilation of users such as `rust-attributes.cc`; semantic correctness depends on broader attribute-handling tests.
