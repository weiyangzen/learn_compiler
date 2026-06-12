# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/tokenType.ml

## Purpose
This module defines how Menhir represents tokens and terminal-symbol GADTs in generated code, including support for `--only-tokens`, `--external-tokens`, and inspection mode.

## Important APIs/Data Structures
- Naming helpers include `tctoken`, `ttoken`, `tctokengadt`, `ttokengadt`, and `ttokengadtdata`.
- `tokentypedef` emits the `IL.interface` fragment for the `token` type.
- `tokengadtdef` emits the optional indexed `terminal` GADT definition used by inspection mode.
- `produce_tokentypes` materializes `.mli`/`.ml` files and exits early when `Settings.token_type_mode = TokenTypeOnly`.
- `tokendata` and `tokengadtdata` qualify constructor names appropriately when tokens are externalized to another module.

## Control Flow
- `tokentypedef` branches on `Settings.token_type_mode`: generate a sum type locally or abbreviate to `M.token` for external tokens.
- `tokengadtdef` similarly emits either a real GADT or an abbreviation to `M.terminal`, and inserts an `error` constructor ahead of user tokens so table/inspection numbering remains aligned.
- `produce_tokentypes` builds a combined interface fragment, pretty-prints it through `Printer.Make` into `<base>.mli` and `<base>.ml`, then terminates the process with `exit 0`.
- Constructor-qualification helpers at the end ensure generated backend code can refer to token constructors uniformly regardless of whether the token type is local or imported.

## Dependencies
- Opens `UnparameterizedSyntax`, `IL`, and `CodeBits`.
- Reads configuration from `Settings` and emits text via `Printer`.
- Uses `typed_tokens grammar` ordering from the grammar layer, which the comments say is semantically important for inspection/table interop.

## Integration Points
- Table and code backends consume `ttoken`, `tokendata`, and `tokengadtdata` to generate parser code that matches the chosen token-mode policy.
- `produce_tokentypes` is the direct implementation of the standalone token-generation CLI mode.
- Inspection support depends on the token GADT shape emitted here.

## Risks
- Constructor ordering matters for unsafe or assumption-heavy terminal-to-integer conversions elsewhere; the comments explicitly warn about this.
- `produce_tokentypes` has top-level file I/O and exits the process, so calling it in the wrong phase would abort later compilation work.
- The behavior matrix across `TokenTypeOnly`, `TokenTypeAndCode`, and `CodeOnly` is subtle and tightly coupled to backend expectations.

## Test/Build Signals
- The implementation contains strong comments about ordering, compatibility, and why `.ml` and `.mli` outputs can differ under functor parameters.
- Successful runs should be validated by compiling the emitted token files and by checking that inspection mode agrees with runtime table encodings.
