# Research: sources/gcc/gcc/cp/cp-tree.def

## Purpose

`cp-tree.def` is the declarative catalog of C++-specific tree codes used by the GCC C++ frontend beyond the generic `tree.def` set. It defines the names, tree-code classes, operand counts, and in-file semantic documentation for the frontend's custom AST/IR nodes.

## Important APIs/Data Structures

- The core API is the repeated `DEFTREECODE(CODE, STRING, CLASS, OPERANDS)` macro.
- The file documents and defines major families of C++ tree nodes, including:
  - member access and pointer-to-member nodes: `OFFSET_REF`, `PTRMEM_CST`, `SCOPE_REF`, `MEMBER_REF`;
  - allocation/init nodes: `NEW_EXPR`, `DELETE_EXPR`, `AGGR_INIT_EXPR`, `VEC_INIT_EXPR`, `EMPTY_CLASS_EXPR`;
  - template and overload machinery: `TEMPLATE_DECL`, `TEMPLATE_PARM_INDEX`, `TEMPLATE_ID_EXPR`, `OVERLOAD`, `DEFERRED_PARSE`, `DEFERRED_NOEXCEPT`;
  - parsing/lowering placeholders: cast-expression families, `TRY_BLOCK`, `HANDLER`, `IF_STMT`, `EXPR_STMT`, `ADDRESSOF_EXPR`, `ARROW_EXPR`, `STMT_EXPR`;
  - pack-expansion and fold-expression nodes: `TYPE_ARGUMENT_PACK`, `NONTYPE_ARGUMENT_PACK`, `TYPE_PACK_EXPANSION`, `EXPR_PACK_EXPANSION`, `PACK_INDEX_TYPE`, `PACK_INDEX_EXPR`, fold-expression codes;
  - trait and modern-language nodes: `TRAIT_EXPR`, `TRAIT_TYPE`, `LAMBDA_EXPR`, `DECLTYPE_TYPE`, `CONSTRAINT_INFO`, `REQUIRES_EXPR`, coroutine nodes, contract nodes, reflection nodes.
- Each entry embeds structural metadata:
  - the textual dump name;
  - the tree-code class such as `tcc_expression`, `tcc_type`, `tcc_statement`, `tcc_exceptional`;
  - the fixed operand count when applicable.

## Control Flow

The file itself has no runtime control flow. It is a definition source used by macro inclusion to generate enums, lookup tables, checking macros, and structural metadata across the frontend.

Its practical “flow” is organizational:

- Early sections define long-standing core C++ nodes for member access, templates, exceptions, and parsing placeholders.
- Middle sections add C++11-and-later constructs such as static assertions, packs, fold expressions, traits, lambdas, and decltype.
- Later sections extend the catalog for concepts, coroutines, contracts, TU-local entities for modules, and C++26 reflection/splice support.

The in-file comments are part of the contract: many nodes describe operand meaning, storage conventions, and temporary/frontend-only status that downstream code relies on during parsing, semantic analysis, folding, genericization, and gimplification.

## Dependencies

- Depends on the generic tree-definition machinery that includes `tree.def`-style files under various macro definitions.
- The documented tree-code classes (`tcc_expression`, `tcc_type`, `tcc_statement`, etc.) tie it directly to GCC's core tree infrastructure.
- Consumers such as `cp_common_init_ts()` and `cp_tree_size()` in shared C++ code must stay synchronized with the set and meaning of codes defined here.

## Integration Points

- Parser, semantic analysis, template instantiation, genericization, and gimplification all consume codes defined here.
- `cp-gimplify.cc` explicitly lowers many of the nodes cataloged here, including `IF_STMT`, `TRY_BLOCK`, `HANDLER`, `USING_STMT`, `PTRMEM_CST`, `SPACESHIP_EXPR`, contracts nodes, and reflection-related forms.
- Trait-related entries connect to `cp-trait.def` and the frontend's trait constructors/finishers.
- Tree allocation/GC support in shared C++ hook code depends on this file's code set to know sizes and structure tags.

## Risks

- This file is a single source of truth for frontend-only node identity. Adding, removing, or reclassifying a code has wide impact across parsers, walkers, GC metadata, dumps, and middle-end handoff.
- Comments document many non-obvious invariants, such as frontend-only temporary use, operand meanings, and special representation rules; failing to update comments together with semantics would mislead future maintenance.
- Ordering can matter: the file explicitly notes optimized ordering for some template-related codes to preserve fast checking macros.
- Modern feature growth is visible here: concepts, coroutines, contracts, modules/TU-local entities, and reflection all add nodes. That breadth makes omissions in later consumers likely when new codes are introduced.

## Test/Build Signals

- Structural synchronization is the main signal: successful compilation of generated enums/checkers and correct tree allocation/tagging in consumers.
- Because many nodes are temporary frontend constructs, regressions usually surface in parser, template, genericization, or gimplification tests rather than isolated unit tests.
- Feature-specific regression suites for concepts, coroutines, contracts, modules, and reflection are especially important because this file is where those families first become concrete tree identities.
