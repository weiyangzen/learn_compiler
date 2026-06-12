# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/lr0.ml

## Purpose
`lr0.ml` builds the LR(0) automaton and exposes efficient helpers for constructing LR(1) states on top of it. It is the bridge between raw item closure and the higher-level LR(1) automaton builder in `lr1.ml`.

## Important APIs/data structures
The module defines LR(0) `node = int`, a depth-first built automaton stored in `InfiniteArray`s, and encoded LR(1) states as `node * TerminalSet.t array`. `SymbolicLookahead` represents concrete terminal sets plus compressed variable sets; `SymbolicClosure = Item.Closure(SymbolicLookahead)` performs closure once over symbolic variables. Public APIs include `entry`, `items`, `incoming_symbol`, `start`, `core`, `export`, `closure`, `transitions`, `reductions`, `equal`, `subsume`, `compatible`, `eos_compatible`, `error_compatible`, `union`, and `restrict`.

## Control flow
Construction starts from every start production, recursively `explore`s LR(0) item sets, computes symbolic closure for each state, records symbolic reductions/transitions, and interns discovered states through a hash table. After the automaton is frozen, LR(1) operations reinterpret precomputed symbolic transition/reduction metadata against a concrete lookahead array. Compatibility checks are then used by `lr1.ml` to decide when merged states are safe.

## Dependencies
Major dependencies are `Grammar`, `MenhirLib.InfiniteArray`, `Item`, `CompressedBitSet`, `Analysis` through item closure, `TerminalSet`, `SymbolMap`, `ProductionMap`, `Error`, and `Time`.

## Integration points
`lr1.ml` is the primary consumer: it uses LR(0) entry states, transition functions, and compatibility predicates during Pager-style state merging. `lr1partial.ml` uses `restrict`, `export`, and `transitions` to simulate canonical LR(1) behavior for conflict explanations.

## Risks
The symbolic encoding is performance-critical and correctness-critical. Bugs in `interpret`, item ordering, or array length assumptions would silently corrupt lookahead propagation. The compatibility predicates implement nuanced parser-theory rules, including special handling for `#` and `error`; changing them can alter automaton size and error semantics substantially.

## Test/build signals
The module logs LR(0) state counts and timestamps, which are build-time observability signals. Successful LR(1) construction, stable conflict counts, and consistent conflict explanations are the strongest indirect tests.
