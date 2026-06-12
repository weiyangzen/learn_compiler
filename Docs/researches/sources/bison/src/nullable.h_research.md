# Research: sources/bison/src/nullable.h

## Purpose
This header exposes the nullable-nonterminal table and the lifecycle functions that compute and free it. It is the contract other grammar-analysis passes use when they need to know whether a nonterminal can derive the empty string.

## Important APIs/Data Structures
The central exported datum is `extern bool *nullable`, indexed by `symbol_number - ntokens` for nonterminals. The API consists of `nullable_compute()` and `nullable_free()`.

## Control Flow
No executable logic appears here. The implied control flow is phase-based: compute after grammar reduction and before any consumer needs nullable information, then free during final cleanup.

## Dependencies
The header itself is tiny and does not include other project headers, relying on prior inclusion of boolean support through broader compilation context.

## Integration Points
Consumers such as `lalr.c`, `ielr.c`, and `lssi.c` read this table when propagating follows or lookaheads across nullable nonterminal tails.

## Risks
The indexing rule is easy to misuse because it applies only to nonterminals. Any consumer that tests tokens or uses raw symbol numbers without subtracting `ntokens` will read invalid memory or bogus values.

## Test/Build Signals
`local.mk` includes the header and implementation in the build. Validation is mostly indirect through grammar analyses that depend on nullable correctness.
