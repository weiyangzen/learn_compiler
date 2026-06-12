# Research: sources/coccinelle/coccinelle.ml

## Purpose
This module is the OCaml embedding entrypoint for Coccinelle. Its job is not to implement the engine itself, but to reset a large cross-module global state snapshot to known initial values and then invoke the normal command-line entry logic with a supplied argument string.

## Important APIs/Data Structures
- A long sequence of `__init_*` bindings captures startup values from global refs across modules such as:
  - `Common`
  - `Flag_ctl`
  - `Flag_matcher`
  - `Flag_cocci`
  - `Flag`
  - `Iteration`
  - `Regexp`
  - `Flag_parsing_c`
  - `Includes`
  - `Lexer_parser`
  - `Parse_c`
  - `Parsing_stat`
  - `Data`
  - `Flag_parsing_cocci`
  - `Pycocci`
  - `Yes_pycocci`
- Public function:
  - `coccinelle : string -> unit`
- Final dispatch:
  - `Enter.main_with_better_error_report ("" :: Str.split ...)`

## Control Flow
1. Module initialization captures the initial value of hundreds of global references at load time.
2. `coccinelle arglist` writes those captured values back into the corresponding refs, effectively resetting the engine to a pristine baseline.
3. It tokenizes the provided argument string on whitespace using `Str.split`.
4. It prepends an empty argv0 placeholder and calls `Enter.main_with_better_error_report`, reusing the standard command-line path from embedded OCaml code.

## Dependencies
- Depends on `Coccinelle_modules` aggregating the engine’s module graph.
- Uses `Str` for simple argument splitting.
- Relies on the entire Coccinelle global-state architecture, because its main task is state restoration across those modules.

## Integration Points
- This is the bridge for invoking Coccinelle from other OCaml code without forking a process.
- It is especially important for repeated embedded invocations in one process, where stale global flags or parser state would otherwise leak between runs.
- Exported through `coccinelle.mli` as the single supported function.

## Risks
- The reset list is manually enumerated and therefore easy to let drift. Any newly added global ref not captured here may leak state across invocations.
- `Str.split` is a simplistic argument parser and does not preserve shell quoting semantics, so embedded callers cannot pass arbitrary command lines faithfully.
- Resetting globals does not guarantee all hidden state is restored if some modules maintain side effects outside refs.

## Test/Build Signals
- Build signal is strong because the file depends on many modules staying linkable and ref names remaining valid.
- Runtime validation should include repeated in-process invocations with different flags to ensure state does not bleed across calls.
