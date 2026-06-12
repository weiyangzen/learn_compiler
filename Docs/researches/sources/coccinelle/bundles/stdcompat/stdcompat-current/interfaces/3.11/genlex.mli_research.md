# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.11/genlex.mli

## Purpose
This file captures the OCaml 3.11 public interface for `genlex` inside `stdcompat`. Its role is to pin standard-library compatibility signatures so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `make_lexer`. The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val make_lexer : string list -> char Stream.t -> token Stream.t`

Key type definitions include `type token`.

Representative type/module entries:
- `type token = | Kwd of string | Ident of string | Int of int | Float of float | String of string | Char of char`

## Control Flow
The main execution path is incremental consumption of tokens or stream items. State advances through parser/lexer buffers or lazy stream nodes, with exceptional exits used to signal parse failure, empty streams, or generated parser termination.

## Dependencies
`Stream`

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. Type references show direct coupling to `Stream`.

## Risks
Key risks include stateful parser/formatter entry points are sensitive to malformed inputs, partial buffers, and callback side effects.

## Test/Build Signals
The path under `interfaces/3.11` is itself a build signal: this file is meant to mirror the OCaml 3.11 signature surface for `stdcompat`. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
