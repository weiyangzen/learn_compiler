# Research: sources/gcc/gcc/algol68/a68-low-complex.cc

## Purpose
`a68-low-complex.cc` provides lowering helpers for Algol 68 complex values (`COMPL` family). It builds structured complex values, extracts real and imaginary parts, computes conjugates, and widens real scalars into complex values.

## Important APIs and data structures
- `a68_complex_i`: constructs a complex record value using the mode's `CTYPE`.
- `a68_complex_re`, `a68_complex_im`: field extractors via `COMPONENT_REF`.
- `a68_complex_conj`: converts the record-like representation into a GCC `COMPLEX_EXPR`, applies `CONJ_EXPR`, then reconstructs the Algol record layout.
- `a68_complex_widen_from_real`: allocates a temporary complex value, finds its `"re"` field, stores the provided real part, and leaves the imaginary part at skip/default.
- Complex modes are represented as record types whose first two fields are real and imaginary components.

## Control flow
- Constructor/extractor helpers are direct field manipulations.
- Conjugation saves the operand once, forms a temporary GCC complex scalar from extracted parts, conjugates it, then repacks the result into Algol's record representation.
- Widening validates the real input type against the requested complex mode, pushes a temporary range, creates a skip-initialized complex temporary, writes only the real field, and yields the temporary expression.

## Dependencies
- GCC tree constructors and complex-expression nodes.
- `a68.h` for type globals, mode predicates, temporary/range helpers, and mangled identifier lookup.

## Integration points
- Used by coercion lowering for real-to-complex widening.
- Relies on mode-lowering code to have already created compatible complex record types with fields named consistently, especially `"re"`.

## Risks
- `a68_complex_widen_from_real` searches fields by mangled identifier `"re"` at runtime; any representation change in complex mode lowering will break widening.
- The Algol front end represents complex numbers as records, not native GCC complex types, so conversions in and out of `COMPLEX_EXPR` are manual and must stay synchronized.

## Test/build signals
- Assertions verify expected real-type pairing for each complex mode.
- Build success depends on `CTYPE(mode)` being non-null and field layout matching the assumptions made here.
- No explicit runtime checks exist; failures manifest as malformed tree typing or wrong field selection.
