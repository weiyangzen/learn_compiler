# Research: sources/bison/src/assoc.c

- Purpose: Implements the textual rendering of associativity values for diagnostics and reports.
- Important APIs/data structures: `assoc_to_string(assoc a)`.
- Control flow: A `switch` maps each enum value to the user-facing directive spelling or an "undefined associativity" string; unreachable values fall through to `abort()`.
- Dependencies: `assoc.h`, `system.h`, and the C runtime `abort`.
- Integration points: Any caller that needs human-readable precedence/associativity text can use this instead of hard-coding directive names.
- Risks: Unknown enum values are treated as internal corruption and crash the process rather than degrading gracefully.
- Test/build signals: Exhaustive `switch` coverage and the hard `abort()` make invalid associativity values fail fast during development.
