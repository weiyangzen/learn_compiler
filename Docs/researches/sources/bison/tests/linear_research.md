# Research: sources/bison/tests/linear

Purpose
- Ruby helper script that generates a synthetic Bison grammar whose LALR(1) automaton has a controllable number of states, mainly for edge-case testing around state-count boundaries.

Important APIs/Data Structures
- Defines a `Linear` class with `initialize`, `nterms`, `rules`, and `to_s`.
- Uses derived fields `@states`, `@cols`, `@lines`, `@rest`, and `@n` to shape the generated grammar.

Control Flow
- `initialize` converts the requested state count into a rectangular-ish layout of token-producing rules.
- `nterms` emits the start rule RHS symbol list, and `rules` emits the chain of token rules that create the desired automaton size pattern.
- `to_s` prints a full grammar with `%debug`, `%define` directives, a simple lexer, and `main`.
- The script ends by constructing `Linear.new(ARGV[0].to_i)` and printing the grammar.

Dependencies
- Depends only on the Ruby standard library and a Bison-compatible test environment that will later compile/run the emitted grammar.

Integration Points
- Intended for the Bison testsuite as a grammar generator rather than as part of the product binary.
- The generated grammar exercises parser table sizing, debug output, LAC, verbose errors, and value printers.

Risks
- The state-count mapping is heuristic and encoded implicitly in the layout formulas, so changes to Bison's automaton construction could invalidate the expected relationship between requested and actual states.
- The script assumes valid numeric input on `ARGV[0]`.

Test/Build Signals
- The main signal is the downstream testsuite using generated grammars around thresholds such as 256 and 257 states.
- Build/runtime issues would appear when the emitted grammar no longer compiles or yields the intended automaton size.
