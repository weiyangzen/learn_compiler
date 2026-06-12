# Research: sources/gcc/gcc/testsuite/gm2/types/run/pass/d.def

## Purpose
This definition module declares the Modula-2 view of a C data layout used for cross-language ABI verification. It maps a variant record onto the C struct/union defined in `d.c` and exports a test procedure for runtime checking.

## Important APIs/Data Structures
- `DEFINITION MODULE FOR "C" d` marks the module as a foreign C binding.
- Exported type `this` is a variant `RECORD` with outer `CASE tag: CARDINAL` and inner `CASE bar: BOOLEAN`.
- Exported procedure `test (VAR s: this; n: CARDINAL; v: INTEGER)` corresponds to the C validator.

## Control Flow
- A Modula-2 caller populates `this`, then invokes `test` with a selector `n` and expected value `v`.
- The actual field-by-field validation runs in the C implementation.
- The variant structure itself is the main subject of the test, not algorithmic behavior.

## Dependencies
- Depends on the foreign C implementation in `d.c`.
- Relies on GNU Modula-2 `FOR "C"` interoperability support and its record layout rules.

## Integration Points
- Bridges the Modula-2 front end’s variant-record representation to the C ABI.
- The exported type and procedure signatures must match the C side exactly for the test to be meaningful.

## Risks
- Variant record layout and boolean representation are ABI-sensitive.
- Any mismatch in field order, selector type width, or trailing-field placement invalidates the interoperability claim.
- The use of `CARDINAL` on the Modula-2 side vs `int`/`bool` on the C side depends on the compiler’s foreign-type mapping.

## Test/Build Signals
- Located in `types/run/pass`, indicating successful runtime interop is expected.
- The paired C validator makes this a strong execution-time ABI signal rather than a compile-only declaration test.
