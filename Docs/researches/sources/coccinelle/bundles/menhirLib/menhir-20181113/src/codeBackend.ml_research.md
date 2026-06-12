# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/codeBackend.ml

## Purpose
This is Menhir’s code-based parser generator. It turns the analyzed LR automaton and grammar into an IL program containing parser entry points, state runners, reduction functions, goto functions, and error-recovery code.

## Important APIs/Data Structures
- `Run` is the backend functor; its public output is `program : IL.program`.
- Naming helpers define generated identifiers for `run`, `goto`, `reduce`, `error`, `errorcase`, `discard`, `initenv`, and state constructors.
- Generated runtime types include the parser environment record `envtypedef` and the represented-state sum type `statetypedef`.
- Major helpers include `runpushes`, `gotopushes`, `shiftreduce`, `runparams`, `reduceparams`, `call_run`, `call_reduce`, `call_goto`, `rundef`, `reducebody`, `gotobody`, `errorbody`, `entrydef`, `discardbody`, and `initenvdef`.

## Control Flow
The module first derives calling conventions and stack-layout decisions from `Invariant`, `Default`, and LR graph properties. It then generates:
1. `run` functions for each state, which optionally push a stack cell, fetch or reuse lookahead, and dispatch over shifts, reductions, or error initiation.
2. `reduce` functions for productions, which pattern-match stack shapes, bind semantic values and positions, execute the semantic action once, and continue through `goto` or error handling.
3. `goto` functions for nonterminals, which optionally push the reduced cell and dispatch on the recovered state.
4. `error` functions plus a global `errorcase` dispatcher, which either shift/reduce on `error` or unwind the stack until a recoverable state or final `Error` raise.
5. Entry points that allocate the initial environment and sentinel stack cell before invoking the start state's `run`.
Finally it assembles all generated definitions, preludes, postludes, and the `MenhirBasics` module into one `IL.program`.

## Dependencies
It depends heavily on `Grammar`, `IL`, `CodeBits`, `CodePieces`, `TokenType`, `Interface`, `Invariant`, `Default`, `Lr1`, `Production`, `Action`, `Front`, `Settings`, `Error`, and `Time`.

## Integration Points
`back.ml` invokes `CodeBackend.Run` when the table backend is not selected, then runs `Inliner.inline` over `program`. The generator shares naming conventions and token/basic-module helpers with `codePieces` and `codeBits`.

## Risks
This module encodes many subtle invariants: when stack cells are physically allocated, which states are represented, when `env.error` can be set, and how epsilon reductions recover positions from the sentinel stack cell. Several assertions and comments explicitly acknowledge “dangerous” assumptions. Small mismatches with `Invariant` or `Action` metadata can produce invalid generated parsers rather than localized failures.

## Test/Build Signals
High-value signals include: generated parsers accept/reject like the automaton, `shiftreduce` optimization does not change semantics, `%inline` and semantic-action exceptions trigger the right code paths, entry points carry correct types, error recovery can shift or reduce on `error`, and trace mode emits readable transitions. Build-level tests should also verify that parsers with no recoverable path never raise `Error` if `can_die` stayed false.
