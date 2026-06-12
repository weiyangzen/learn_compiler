# Research: sources/gcc/gcc/testsuite/gm2/projects/pim/run/pass/tower/advflex.def

## Purpose
This definition module declares the Modula-2 interface to the adventure lexer used by the tower test. It exposes token kinds, current token state, and source-management procedures implemented on the C side.

## Important APIs/Data Structures
- `toktype` enumerates all lexical categories, including room/door/wall keywords, integers, EOF, and `randomizetok`.
- Mutable exported variables `currenttoken` and `currentinteger` expose the last scanned token and parsed numeric value.
- Procedures `OpenSource`, `CloseSource`, `GetLineNo`, `error`, and `GetToken` form the scanner API.
- `ADDRESS` imported from `SYSTEM` is used for C-style string pointers and error text.

## Control Flow
- Callers open a source with `OpenSource`, then repeatedly invoke `GetToken`.
- Each `GetToken` call updates `currenttoken`, and integer tokens also update `currentinteger`.
- `GetLineNo` and `error` support diagnostics during parser/test execution.
- `CloseSource` terminates scanner use and releases any underlying file state.

## Dependencies
- Imports `ADDRESS` from `SYSTEM`.
- Depends on a matching implementation, here provided by the generated C scanner in `advflex.c` and any Modula-2 foreign binding glue.

## Integration Points
- Forms the stable compiler-visible contract for the tower lexer.
- Its token enum ordering must match the C implementation exactly.
- Used by parser/test modules in the same project to drive lexical analysis.

## Risks
- The use of raw `ADDRESS` means string lifetime and encoding are unmanaged at the type level.
- The API relies on shared global state (`currenttoken`, `currentinteger`), which makes concurrent use unsafe.
- If token names or ordering diverge from `advflex.c`, callers will interpret tokens incorrectly.

## Test/Build Signals
- Placement in `run/pass/tower` indicates this interface participates in a runtime-success scenario.
- The exported procedures and variables are minimal, suggesting the test exercises scanner interoperability rather than a large library surface.
