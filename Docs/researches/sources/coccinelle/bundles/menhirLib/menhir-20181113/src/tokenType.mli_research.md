# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/tokenType.mli

## Purpose
This interface defines the token-type and terminal-GADT services that Menhir backends use to talk about terminals in generated code.

## Important APIs/Data Structures
- It exposes `ttoken : IL.typ` as the canonical token type reference.
- Naming helpers are `tokendata`, `tctokengadt`, `ttokengadt`, and `tokengadtdata`.
- Structural generators are `tokentypedef` and `tokengadtdef`.
- `produce_tokentypes` is the side-effecting early-exit helper for `--only-tokens`.

## Control Flow
- Interface-only file. Comments document the mode-dependent behavior: local token definitions versus external abbreviations, and optional GADT emission only in inspection mode.

## Dependencies
- Depends on `IL.typ`, `IL.interface`, and `UnparameterizedSyntax.grammar`.

## Integration Points
- The code and table backends rely on this signature to stay agnostic about whether token definitions are generated inline or imported.
- The interface bridges grammar analysis and emitted OCaml type declarations.

## Risks
- Several guarantees are semantic rather than type-enforced, especially the relationship between inspection mode and GADT availability.
- `produce_tokentypes` performs output and exit behavior that is only hinted at by its name and comments.

## Test/Build Signals
- The signature is central to backend interoperability: mismatches here would surface quickly as generated-code compilation failures.
