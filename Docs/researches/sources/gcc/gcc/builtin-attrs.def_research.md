# Research: sources/gcc/gcc/builtin-attrs.def

## Purpose
`builtin-attrs.def` is a declarative inventory used to construct GCC tree nodes representing attributes applied by default to built-in functions. It does not implement attribute semantics itself; instead, it provides a reusable macro-driven specification for identifiers, literal arguments, and common attribute-list combinations that other code can instantiate by defining the required `DEF_ATTR_*` macros before inclusion.

## Important APIs/data structures
- Required inclusion-time macros documented at the top of the file:
  `DEF_ATTR_NULL_TREE`, `DEF_ATTR_INT`, `DEF_ATTR_IDENT`, and `DEF_ATTR_TREE_LIST`.
- Local helper macros used to compress repetitive declarations:
  `DEF_ATTR_FOR_INT`, `DEF_ATTR_FOR_STRING`, `DEF_LIST_INT_INT`, `DEF_LIST_INT_INT_INT`, `DEF_FORMAT_ATTRIBUTE`, `DEF_FORMAT_ATTRIBUTE_NOTHROW`, `DEF_FORMAT_ATTRIBUTE_BOTH`, `DEF_FORMAT_ATTRIBUTE_NONNULL`, `DEF_CALLBACK_ATTRIBUTE`, and `DEF_FORMAT_ARG_ATTRIBUTE`.
- Important enumerated attribute identifiers include:
  `ATTR_ALLOC_SIZE`, `ATTR_FORMAT`, `ATTR_FORMAT_ARG`, `ATTR_MALLOC`, `ATTR_NONNULL`, `ATTR_NONNULL_IF_NONZERO`, `ATTR_NORETURN`, `ATTR_NOTHROW`, `ATTR_LEAF`, `ATTR_FNSPEC`, `ATTR_PURE`, `ATTR_TYPEGENERIC`, `ATTR_RETURNS_NONNULL`, `ATTR_WARN_UNUSED_RESULT`, `ATTR_CALLBACK`, and transactional-memory markers such as `ATTR_TM_REGPARM` and `ATTR_TM_TMPURE`.
- Most emitted values are chained `TREE_LIST` combinations such as `ATTR_NOTHROW_LIST`, `ATTR_MALLOC_NOTHROW_LIST`, `ATTR_NONNULL_1`, `ATTR_FORMAT_PRINTF_...`, and transactional-memory variants.

## Control flow
This file has no runtime control flow. Its effective control flow is the order in which macro expansions occur when another source file includes it.

The expansion pattern is layered:
- It first creates a null tree sentinel and small literal building blocks for integer and string arguments.
- It then creates identifier nodes for built-in-function-related attribute names.
- It composes those atoms into larger `TREE_LIST` chains representing common attribute bundles, such as `nothrow + leaf`, `malloc + warn_unused_result + alloc_size`, `nonnull` on selected arguments, and format-related combinations.
- Later macro blocks derive families of `format`, `callback`, transactional-memory, and `format_arg` attribute lists from compact templates.

Because later definitions reuse earlier enums by name, the include order inside the file is semantically important even though no executable logic runs here.

## Dependencies
- The file depends entirely on the includer to provide the `DEF_ATTR_*` macros that create actual GCC `tree` nodes.
- Comments and symbol names show that the output targets GCC's `tree` and `TREE_LIST` representation rather than standalone data structures.
- The constructed attribute names and lists are tailored specifically to built-in function declarations, not general user-declared attributes, type attributes, or variable attributes.

## Integration points
- Included by GCC code that needs prebuilt attribute trees for builtin declarations.
- Supplies standardized bundles for format-checking builtins (`printf`, `scanf`, `strftime`, `strfmon`), allocation builtins (`malloc`, `calloc`, `realloc`, `alloca` patterns), transactional-memory variants, OpenMP/GOMP callback metadata, and diagnostics-related builtins.
- Encodes argument-position metadata through integer list trees, which downstream builtin registration code can attach directly to function decls.

## Risks
- The file is highly order-dependent: later `DEF_ATTR_TREE_LIST` entries rely on prior enum names being available and correctly shaped.
- Since it is declarative and macro-based, misuse by an includer can silently produce malformed trees if the required macros do not implement the documented contracts.
- Startup-cost comments indicate that each extra identifier contributes to compiler initialization overhead, so unnecessary additions here have global cost.
- The file intentionally only covers attributes used by builtins. Expanding it to unrelated attribute categories would blur that boundary and could create maintenance drift between declaration inventory and actual builtin consumers.

## Test/build signals
- The top-of-file contract explicitly documents the macros the build must provide before inclusion; failure to define them would surface as compile-time errors, not runtime failures.
- The inventory is dense but finite: the file currently contains 175 `DEF_` expansions, which indicates a stable, centrally managed attribute vocabulary for builtin registration.
- Commented groupings around allocation, format, callback, and transactional-memory patterns act as maintenance signals for expected behavior families and likely correspond to builtin declaration coverage elsewhere in GCC.
