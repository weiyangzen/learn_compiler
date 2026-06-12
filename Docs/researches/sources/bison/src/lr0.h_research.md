# Research: sources/bison/src/lr0.h

## Purpose
This header provides the single public entry point for LR(0) state generation. It intentionally keeps the exposed API minimal because the state-construction details are internal to `lr0.c` and the state subsystem.

## Important APIs/Data Structures
The only exported symbol is `generate_states()`. No new data structures are declared here.

## Control Flow
There is no executable logic in the header. The implied phase contract is simple: after grammar reduction, derives/nullable computation, and symbol setup, callers can invoke `generate_states()` to populate the global LR(0) automaton.

## Dependencies
The header is standalone and does not include other project headers, which keeps it cheap to import.

## Integration Points
`main.c` includes this header and uses it as the entry to the automaton-building phase. `lalr.c` and `ielr.c` consume the state graph created by that call rather than calling into `lr0.c` directly.

## Risks
The minimal API means almost all invariants are implicit and live in comments or external phase ordering. Misuse is most likely to come from invoking the function before grammar globals are fully prepared or assuming it also computes lookaheads.

## Test/Build Signals
`local.mk` lists the header alongside `src/lr0.c`. Runtime validation is indirect: if `generate_states()` is wrong, every later parser-construction phase fails or emits inconsistent automata.
