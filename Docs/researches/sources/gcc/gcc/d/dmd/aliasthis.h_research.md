# Research: sources/gcc/gcc/d/dmd/aliasthis.h

## Purpose
This header defines the AST node for D's `alias this` feature, which forwards member lookup and certain conversion behavior through a nominated member.

## Important APIs/data structures
- `class AliasThis : public Dsymbol`
- Core fields:
  - `Identifier *ident`: aliased member name.
  - `Dsymbol *sym`: resolved target symbol.
  - `d_bool isDeprecated_`: cached deprecation state.
- Overrides: `syntaxCopy`, `kind`, `isAliasThis`, `isDeprecated`, `accept`.

## Control flow
The class itself is declarative. In semantic use, an `AliasThis` node starts with the identifier form and later resolves `sym`, after which lookups and conversions can delegate through that member.

## Dependencies
- Depends on `globals.h` and `dsymbol.h`.
- Consumed by aggregate/type semantic logic that performs alias-this resolution.

## Integration points
- `AggregateDeclaration` stores `AliasThis *aliasthis` in `aggregate.h`.
- Type conversion and trait logic consult alias-this metadata when normal lookup/conversion fails.

## Risks
- Alias-this creates non-local lookup/conversion effects, so stale or recursive resolution can produce hard-to-debug semantic loops.
- Deprecation is stored separately and must stay synchronized with the resolved symbol's intended diagnostics.

## Test/build signals
- Signals come from semantic handling of member lookup, implicit conversions, and traits involving alias-this-bearing aggregates.
- Regressions surface as ambiguous lookup, missed conversions, or recursion/forward-reference errors.
