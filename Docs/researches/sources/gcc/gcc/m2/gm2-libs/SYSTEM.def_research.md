# Research: sources/gcc/gcc/m2/gm2-libs/SYSTEM.def

## Purpose

Target-dependent low-level system module that exposes machine-sized types, byte/word constants, address-taking, size queries, bit rotation/shifting, and the builtin exception throw bridge.

## Important APIs/Data Structures

- `BITSPERBYTE` and `BYTESPERWORD` expose target sizing constants as compiler builtins.
- The export list publishes low-level types such as `ADDRESS`, `WORD`, `BYTE`, `CSIZE_T`, `CSSIZE_T`, `COFF_T`, and `CARDINAL64`, with additional target types supplied through template substitution.
- `ADR` returns the address of a variable and is the primary escape hatch from typed values to raw addresses.
- `TSIZE` and, in PIM mode, `SIZE` provide byte-size queries for types and values.
- `ROTATE` and `SHIFT` implement bit-sequence transformations on set-like values.
- `THROW` is the compiler/runtime bridge for GNU Modula-2 exception propagation.
- `TBITSIZE` reports the minimum packed bit width of a type field.

## Control Flow

The definition is declarative rather than algorithmic: user code and compiler-generated code call builtins such as `ADR`, `TSIZE`, `ROTATE`, `SHIFT`, `THROW`, and `TBITSIZE`, and gm2 lowers those calls to target-specific implementations or compiler intrinsics.

## Dependencies

- No `FROM ... IMPORT ...` dependencies are declared in the definition module.

## Integration Points

- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.
- Some exported operations are compiler-recognized builtins, so integration includes code generation as well as ordinary module imports.

## Risks

- The type inventory is target-substituted through placeholders, so downstream assumptions about exact widths can drift across architectures.
- Many facilities are compiler builtins rather than ordinary library procedures, which means documentation or ABI drift can appear without a visible implementation change in this directory.
- The comment notes that some non-standard types may move to another module in the future, so consumers relying on current placement risk compatibility churn.

## Test/Build Signals

The strongest build signals are the builtin annotations and substituted target placeholders such as `@SYSTEM_TYPES@`. Tests should verify target width constants, packed-record bit sizing, and exception interop via `THROW` on each supported backend.
