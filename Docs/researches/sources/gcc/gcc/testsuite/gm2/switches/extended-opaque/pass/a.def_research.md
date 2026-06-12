# Research: sources/gcc/gcc/testsuite/gm2/switches/extended-opaque/pass/a.def

## Purpose
This definition module is a minimal opaque-type testcase for the GNU Modula-2 `extended-opaque` switch. It declares an exported opaque type `foo` and relies on the harness to decide whether that declaration is accepted or rejected under the current switch configuration.

## Important APIs/Data Structures
- Module `a` with `EXPORT QUALIFIED foo`.
- Opaque type declaration `foo ;` without a revealed representation.
- No procedures or imports; the file isolates type-declaration behavior.

## Control Flow
- No runtime flow exists.
- The compiler parses the module, records `foo` as an exported opaque type, and then the switch-specific rules determine whether this form is legal in the current test mode.

## Dependencies
- Depends only on the GNU Modula-2 front end’s opaque-type parsing and switch handling.
- No module imports or companion declarations in this file.

## Integration Points
- Used directly by the `extended-opaque` tests to exercise front-end acceptance rules.
- The exact same surface appearing in both `pass` and `fail` directories shows that behavior changes based on compiler switches or surrounding harness state rather than source complexity.

## Risks
- Read in isolation, the pass/fail distinction is opaque; the real semantic difference is external configuration.
- Opaque type handling often interacts with dialect compatibility, so subtle parser changes can flip expected outcomes.

## Test/Build Signals
- This copy lives in `pass`, so the harness expects successful compilation for the same minimal opaque-type declaration.
- The absence of executable code indicates the signal is compile-time acceptance only.
