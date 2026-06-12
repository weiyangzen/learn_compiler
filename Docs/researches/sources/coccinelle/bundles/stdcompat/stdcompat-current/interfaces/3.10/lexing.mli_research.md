# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.10/lexing.mli
## Purpose
Lexing buffer and position-tracking snapshot used by generated lexers and parsers.

## Important APIs/Data Structures
notable functions: `dummy_pos`, `from_channel`, `from_string`, `from_function`, `lexeme`, `lexeme_char`, `lexeme_start`, `lexeme_end`, `lexeme_start_p`, `lexeme_end_p`, `flush_input`, `sub_lexeme` named types: `position`, `lexbuf`, `lex_tables`

## Control Flow
The central flow is buffer-driven: constructors create a `lexbuf`, producer callbacks refill it, and lexer actions consult `lexeme*` offsets and `position` metadata as tokens are consumed. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `in_channel`.

## Integration Points
This file sits under the versioned `interfaces/3.10` snapshot tree, so its direct role is to preserve the public surface of `lexing` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Refill discipline and position bookkeeping are easy to get wrong in downstream generators, and this signature forms a hard contract with parser/lexer tool output. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Within the listed snapshots, `3.10` is text-identical to `3.09` for this module, which is a strong stability signal. No later drift is visible inside the listed version slice for this module. No newer version is present in the listed work item, so this snapshot is the terminal comparison point here.
