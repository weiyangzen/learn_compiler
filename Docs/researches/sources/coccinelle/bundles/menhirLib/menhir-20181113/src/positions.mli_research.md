# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/positions.mli

## Purpose
This interface defines Menhir’s public location API: abstract position ranges, located values, range composition, and lexer interop helpers.

## Important APIs/Data Structures
- Abstract `type t` hides the exact range representation.
- `type 'a located = { value; position }` is exposed structurally for easy construction and pattern access.
- The interface exports decorators, mappers, joins, formatting helpers, `dummy`, and `positions = t list`.
- `with_cpos`, `cpos`, and `lexbuf` explicitly connect locations to `Lexing.lexbuf`.

## Control Flow
- Interface-only file; the observable control flow is limited to transformation contracts such as “map preserves position” and “join combines start of left with end of right”.
- The abstract `t` forces callers to go through helper functions rather than destructuring position ranges directly.

## Dependencies
- Depends on `Lexing` types throughout.
- Shapes how syntax, lexer, and error-reporting modules exchange source locations.

## Integration Points
- Parser frontends and syntax trees can standardize on `'a located`.
- Diagnostics can rely on `string_of_pos`, `string_of_cpos`, and `positions` without knowing the internal representation.
- Abstracting `t` reduces accidental misuse of raw `(position * position)` pairs.

## Risks
- The interface is broad and somewhat historical, as indicated by the cleanup comment; changing it would affect many downstream modules.
- Since `t` is abstract but `'a located` is concrete, callers can still build inconsistent records if they misuse `dummy` or imported positions.

## Test/Build Signals
- Rich documentation comments show this interface is meant for reuse, not just internal implementation convenience.
- The interface surface suggests downstream compilation stability even if the `.ml` changes representation details later.
