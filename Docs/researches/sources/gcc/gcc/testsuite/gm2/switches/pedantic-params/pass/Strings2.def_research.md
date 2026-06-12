# Research: sources/gcc/gcc/testsuite/gm2/switches/pedantic-params/pass/Strings2.def

## Purpose
This definition module is a large positive pedantic-parameter test for string-oriented `ARRAY OF CHAR` interfaces. It defines a realistic standard-library-style API to prove that the compiler accepts a broad set of legal open-array parameter patterns in pedantic mode.

## Important APIs/Data Structures
- Module `Strings2` with helper type `String1 = ARRAY [0..0] OF CHAR`.
- Comparison enum `CompareResults = (less, equal, greater)`.
- Large API surface built around `ARRAY OF CHAR` parameters: `Length`, `Assign`, `Extract`, `Delete`, `Insert`, `Replace`, `Append`, `Concat`, multiple `Can*` predicates, `Compare`, `Equal`, `FindNext`, `FindPrev`, `FindDiff`, and `Capitalize`.
- Extensive comments specify truncation, capacity, and search semantics, making this file part interface and part behavioral specification.

## Control Flow
- There is no implementation flow inside the definition module.
- The compiler must parse many parameter combinations: value open arrays, `VAR` open arrays, grouped cardinals, booleans, and enum returns.
- The surface area intentionally stresses declaration analysis more than execution.

## Dependencies
- No imports; it relies only on pervasive Modula-2 scalar and array syntax.
- Consumed by the GNU Modula-2 pedantic-parameter tests.

## Integration Points
- Acts as a realistic acceptance baseline for pedantic parameter handling.
- Its wide mix of signatures exercises symbol export, type checking, comment-preserved documentation, and open-array semantics in one file.
- `Strings2` and its sibling module differ mainly by module/type names, so they validate repeatability rather than different semantics.

## Risks
- Large declaration-only interfaces can hide parser regressions until a rare signature form is hit.
- Open-array and `VAR` combinations are exactly the kind of syntax that dialect tightening can accidentally break.
- Because there is no implementation here, failures will surface only through compile-time interface checks.

## Test/Build Signals
- Directory `pedantic-params/pass` means the full declaration surface should compile cleanly.
- The size and realism of the API make it a stronger positive signal than a single toy procedure.
