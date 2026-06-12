# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/interpret.ml

## Purpose
Implements Menhir’s command-line interpretation and error-message tooling: interactive sentence interpretation, validation of error examples, `.messages` file parsing/updating/comparison, and compilation of state-to-message OCaml code.

## Important APIs/Data Structures
- Sentence/run carriers: `run`, `targeted_run`, `filtered_targeted_run`, plus targeted sentence variants.
- Core helpers: `stream`, `start`, `interpret`, `interpret_error_aux`, `print_messages_auto`, `print_messages_item`, `read_messages`, `message_table`, `compile_runs`.
- Public values: `default_message`, `run`.
- `Run(X)` functor contains top-level handlers for CLI options such as `--interpret`, `--compile-errors`, `--compare-errors`, `--update-errors`, and `--echo-errors`.

## Control Flow
The module supports two broad workflows. First, direct interpretation: `setup` reads sentences from stdin, `start` resolves the start nonterminal, `stream` feeds tokens to `ReferenceInterpreter`, and `interpret` prints `ACCEPT`, `REJECT`, or `OVERSHOOT`, optionally showing a CST. Second, error-message tooling: `.messages` files are segmented into runs, each sentence is checked with `interpret_error_aux` to compute the target error state plus spurious reductions, comments are regenerated or preserved, and `compile_runs` emits an OCaml `message` function indexed by LR state number. The enclosing functor executes one CLI branch and exits early when matching settings are present.

## Dependencies
Depends on `Invariant`, `Default`, `Grammar`, `SentenceParserAux`, `ReferenceInterpreter`, `MenhirLib.Convert.Simplified`, `Cst`, `Segment`, `SentenceParser`, `SentenceLexer`, `Printer`, `IL`, `CodeBits`, `Error`, `Settings`, `Positions`, and `Lexing`.

## Integration Points
This module bridges static automaton knowledge with user-maintained `.messages` files and generated `ParserMessages` modules. It also reuses `Invariant` stack summaries to explain error states.

## Risks
The code is highly side-effectful and CLI-oriented, with many early `exit` calls. It assumes `.messages` segmentation alternates in a specific pattern and uses assertions for impossible parser states. Error-state targeting can involve spurious reductions, which the module warns about explicitly because they complicate future expectations.

## Test/Build Signals
Strong runtime signals exist: interpreting sentences, regenerating `.messages` comments, comparing coverage across message files, and compiling message functions. The default placeholder message is part of that workflow contract.
