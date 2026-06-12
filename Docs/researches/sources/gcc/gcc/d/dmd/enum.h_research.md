# Research: sources/gcc/gcc/d/dmd/enum.h

## Purpose
This header defines the AST representation for D enums and enum members, including visibility, cached range/default values, and semantic helper accessors.

## Important APIs/data structures
- `dmd::getDefaultValue(EnumDeclaration *ed, Loc loc)`
- `EnumDeclaration : public ScopeDsymbol`
  - `type`, `memtype`, `visibility`
  - `maxval`, `minval`, `defaultval`
  - backend `sinit`
  - bit-backed flags for deprecation/addition/in-use state
- `EnumMember : public VarDeclaration`
  - `value()` accessor
  - `origValue`, `origType`
  - owning `EnumDeclaration *ed`

## Control flow
Enums begin as scope symbols with optional identifier and member type information, then semantic passes fill in member values, ranges, and default initializer state. `EnumMember` preserves both the original value/type and the post-semantic lowered representation.

## Dependencies
- `dsymbol.h`
- `declaration.h`
- References `Type`, `Expression`, and `Identifier`

## Integration points
- `decl.cc` emits enum TypeInfo and, when needed, a static initializer via `enum_initializer_decl`.
- Semantic code uses `getDefaultValue`, member value storage, and in-use flags to detect cycles and compute enumerator sequences.

## Risks
- Enum state spans semantic and codegen phases; stale `defaultval` or `memtype` data can produce wrong initializers.
- `EnumMember` intentionally preserves pre-cast values, so consumers must choose the right representation for diagnostics vs codegen.

## Test/build signals
- Signals come from enum semantic evaluation, default-value computation, TypeInfo emission, and generated static initializers.
- Regressions appear as wrong member values, bad default initialization, or emitted enum data mismatches.
