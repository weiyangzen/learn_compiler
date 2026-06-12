# Research: sources/gcc/gcc/algol68/a68-types.h

## Purpose
This header is the core type and macro contract for the Algol 68 front end. It defines the parser's object model, global-state records, semantic structures, enum spaces, and the field-access macro vocabulary used throughout the implementation.

## Important APIs/data structures
- Enumerations:
  - `enum a68_stropping`
  - `enum a68_attribute` populated from `a68-parser-attrs.def`
  - `enum a68_tree_index` for globally cached GCC type trees
- Semantic and parser structures:
  - `MOID_T` for modes
  - `NODE_T` and `NODE_INFO_T` for parse-tree nodes
  - `GINFO_T` for extra per-node semantic scratch state
  - `PACK_T`, `POSTULATE_T`, `SOID_T`
  - `TABLE_T` and `TAG_T` for symbol tables
  - `LINE_T`, `TOKEN_T`, `KEYWORD_T`
  - `MODULE_T`, `EXTRACT_T`, `MOIF_T`, `MODE_CACHE_T`, `PARSER_T`, `A68_T`, `LOW_CTX_T`
- Status and helper macros:
  - `STATUS_SET`, `STATUS_CLEAR`, `STATUS_TEST`
  - Field accessors such as `MOID(p)`, `TABLE(p)`, `TAX(p)`, `NSYMBOL(p)`, `USE(p)`, `PUBLICIZED(p)`
  - Predicates such as `IS`, `IS_REF`, `IS_FLEX`, `IS_ROW`, `IS_STRUCT`, `IS_UNION`

## Control flow
- There is no runtime control flow, but this file determines the structural invariants every front-end phase follows.
- Comments embedded alongside the struct definitions explain semantic interpretation of fields like `MOID_T::sub`, `NODE_T::sequence`, `TABLE_T::previous`, and `TAG_T::youngest_environ`, which effectively define the contracts respected by parser, checker, and lowering passes.
- The macro layer also establishes the code style of the front end: almost all implementation files manipulate objects through these uppercase accessors rather than raw struct member names.

## Dependencies
- Includes `config.h`, `system.h`, `<setjmp.h>`, and GCC's `vec.h`.
- Uses GCC GC annotations (`GTY`) and GCC tree types (`tree`) throughout its structure declarations.
- Depends on `BUFFER_SIZE` and related constants defined before inclusion by `a68.h`.

## Integration points
- Included transitively by essentially every Algol 68 source file through `a68.h`.
- Defines the memory layout and semantic contract shared across parser, diagnostics, import/export, and lowering subsystems.
- `PARSER_T` and `A68_T` here determine how global state is partitioned between parser-local and front-end-wide concerns.
- `LOW_CTX_T` links parser structures to the later lowering stage, so this header spans the full front-end pipeline.

## Risks
- The macro-heavy API improves terseness but obscures data ownership and mutability; it is easy to write code that changes semantic state without obvious structure references.
- Many comments mark fields as `XXX` or describe legacy behavior inherited from Algol 68 Genie, which suggests some invariants are historical rather than fully reevaluated for GCC.
- Because nearly every source file depends on this header, small structural changes can trigger wide rebuilds and subtle ABI-like mismatches across the front end.
- The same header mixes parser, semantic, module-interface, and lowering concerns, increasing coupling.

## Test/build signals
- Successful compilation of the entire front end is a strong signal because this header is ubiquitous and type-checks a large cross-section of the implementation.
- GC-annotated structures imply GCC's GGC and PCH/build machinery are important indirect validation points.
- There are no direct tests here; practical checks include parser correctness, diagnostics, export/import behavior, and lowering stability, all of which depend on these type definitions being consistent.
