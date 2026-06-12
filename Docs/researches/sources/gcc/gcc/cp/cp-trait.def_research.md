# Research: sources/gcc/gcc/cp/cp-trait.def

## Purpose

`cp-trait.def` is the declarative registry of C++ frontend built-in traits. It lists the internal trait codes, user-visible spellings, result categories (expression vs type), and arity conventions used to generate trait enums/tables elsewhere in the frontend.

## Important APIs/Data Structures

- Macro protocol:
  - `DEFTRAIT`
  - `DEFTRAIT_EXPR(CODE, NAME, ARITY)`
  - `DEFTRAIT_TYPE(CODE, NAME, ARITY)`
- Trait metadata fields embedded in each entry:
  - internal code such as `IS_SAME`, `UNDERLYING_TYPE`, `TYPE_PACK_ELEMENT`;
  - spelling such as `__is_same`, `__underlying_type`, `__type_pack_element`;
  - arity, where `1` and `2` are fixed counts and `-1` means “at least one argument”.
- Expression-yielding traits include semantic predicates like `__is_class`, `__is_constructible`, `__is_trivially_copyable`, `__builtin_is_virtual_base_of`, and `__builtin_structured_binding_size`.
- Type-yielding traits include transformations like `__add_pointer`, `__remove_cvref`, `__decay`, `__underlying_type`, and the pack-producing `__bases` / `__direct_bases`.

## Control Flow

This file has no runtime control flow. It is included multiple times under different macro definitions to generate trait-related compiler data structures.

The inclusion pattern is:

- If `DEFTRAIT` is supplied, the file derives default `DEFTRAIT_EXPR` and `DEFTRAIT_TYPE` wrappers that tag entries with either `tcc_expression` or `tcc_type`.
- If only one of the specialized macros is defined, the other defaults to a no-op.
- The body then emits one macro invocation per trait entry.
- At the end, temporary macro definitions are cleaned up with `#undef`.

This pattern lets other source files reuse the same single source of truth to build enums, lookup tables, parser support, or trait dispatch logic.

## Dependencies

- Depends on includers defining one or more of the expected macros before inclusion.
- The introductory comments explicitly say the actual trait semantics are implemented elsewhere in `finish_trait_expr` and `finish_trait_type`, so this file depends on those consumers honoring the same trait codes.
- The `tcc_expression` and `tcc_type` categories it references tie it to GCC tree-code classification.

## Integration Points

- Parser and semantic layers can include this file to recognize supported trait spellings and map them to internal trait kinds.
- Tree construction uses the codes here for `TRAIT_EXPR` and `TRAIT_TYPE` nodes mentioned in the comments.
- The file also encodes special cases: `BASES` and `DIRECT_BASES` are documented as yielding type packs and being represented specially rather than as ordinary `TRAIT_TYPE` nodes.
- The trailing `IS_DEDUCIBLE` entry includes a deliberate spelling quirk (`"__is_deducible "`) to avoid direct usage in GCC 13, showing this registry can carry compatibility hacks as data.

## Risks

- Because this file is declarative and shared by macro inclusion, any edit changes every consumer simultaneously. A typo in a spelling, arity, or code name can desynchronize parsing, semantic dispatch, and diagnostics.
- The `-1` arity convention is compact but easy to misuse if a consumer assumes fixed arity.
- Comments note representation exceptions for `BASES` and `DIRECT_BASES`; consumers that treat all type traits uniformly would mishandle those cases.
- The compatibility workaround for `IS_DEDUCIBLE` shows that some entries are policy-sensitive rather than purely semantic, so “cleanup” edits can accidentally re-enable unwanted behavior.

## Test/Build Signals

- Successful regeneration/compilation of all trait consumers is the first build signal, since macro-inclusion registries often fail at compile time if signatures drift.
- Functional tests should cover both expression and type traits, especially variadic traits (`ARITY == -1`) and the special pack-yielding base traits.
- The file itself contains no runtime logic, so coverage comes from parser/semantic tests that ensure each listed spelling is accepted and dispatched correctly.
