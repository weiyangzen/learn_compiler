# Research: sources/gcc/gcc/m2/gm2-libs/LegacyReal.def

## Purpose

The definition module exposes the public interface for `LegacyReal`. The header summary describes it as: LegacyReal.def provides a legacy definition for REAL.

## Important APIs/Data Structures

- `REAL = SHORTREAL` aliases the historical `REAL` name to `SHORTREAL`.

## Control Flow

There is no runtime control flow here. The definition changes type resolution only: importing modules that refer to `REAL` receive the alias at compile time.

## Dependencies

- No `FROM ... IMPORT ...` dependencies are declared in the definition module.

## Integration Points

- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.

## Risks

- Type aliasing can silently change precision expectations when older code assumes `REAL` has a wider representation.
- Because the module exports only a type synonym, most failures would show up indirectly in arithmetic or FFI code that depends on exact widths.

## Test/Build Signals

The main signal is compatibility: code that imports `LegacyReal` should compile with the expected `REAL` width, and mixed modules should be tested for any precision-sensitive behavior.
