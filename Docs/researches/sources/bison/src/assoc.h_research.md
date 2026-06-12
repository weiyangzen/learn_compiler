# Research: sources/bison/src/assoc.h

- Purpose: Defines the parser associativity enumeration used by precedence and conflict-resolution code.
- Important APIs/data structures: `enum assoc` values `undef_assoc`, `right_assoc`, `left_assoc`, `non_assoc`, and `precedence_assoc`; declaration `assoc_to_string`.
- Control flow: Consumers store an `assoc` value on tokens or rules and pass it to reporting or resolution code when precedence ties need to be interpreted.
- Dependencies: None beyond basic C enum support.
- Integration points: Referenced by conflict resolution and diagnostic code that needs to print or branch on `%left`, `%right`, `%nonassoc`, and `%precedence`.
- Risks: The enum order is relied on only symbolically, but callers must handle all cases because `undef_assoc` is treated as an invalid runtime state in some resolution paths.
- Test/build signals: The presence of the string conversion declaration provides the stable textual form used in diagnostics and reports.
