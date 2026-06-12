# Research: sources/gcc/gcc/tree.def

## Purpose

`tree.def` is GCC's declarative inventory of tree node kinds. Each `DEFTREECODE` entry assigns a symbolic code name, serialized string name, broad tree class (`tcc_*`), and fixed operand count where applicable. The file is also a dense contract document: comments define semantic invariants, field ownership, operand meaning, and layout expectations for every major node family.

This file is not executable logic by itself. Its primary role is to provide a single authoritative specification that other GCC headers and source generators/macros consume when building tree-code enums, classification helpers, structural assumptions, and debug/string tables. The repeated warnings about preserving code order indicate that the file also encodes performance-sensitive ranges used by downstream macros and predicates rather than acting as a simple unordered list.

## Important APIs/Data Structures

The core interface is the macro form:

```c
DEFTREECODE (CODE, "name", tcc_category, operand_slots)
```

Key data and metadata concepts documented in the file:

- `tcc_*` categories partition nodes by storage/layout and behavior, including `tcc_exceptional`, `tcc_type`, `tcc_constant`, `tcc_declaration`, `tcc_reference`, `tcc_expression`, `tcc_statement`, `tcc_unary`, `tcc_binary`, `tcc_comparison`, and `tcc_vl_exp` for variably-sized expressions such as `CALL_EXPR` ([tree.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/tree.def:641)).
- The fourth `DEFTREECODE` argument is structural metadata. For classes backed by `struct tree_exp`, it is the number of argument slots to allocate; for other node layouts it must be zero, with language hooks responsible for sizing language-specific nodes.
- The comments define the expected fields and payloads for many node families rather than through C structs here. Examples include type fields such as `TYPE_SIZE`, `TYPE_MODE`, `TYPE_POINTER_TO`, and `TYPE_CONTEXT`; declaration fields such as `DECL_NAME`, `DECL_CONTEXT`, `DECL_INITIAL`, and `DECL_ARGUMENTS`; and expression operands such as `OMP_FOR_*`, `CASE_*`, or `OBJ_TYPE_REF_*`.
- The file classifies broad IR domains:
  - exceptional and support nodes like `ERROR_MARK`, `TREE_LIST`, `TREE_VEC`, `BLOCK`, `STATEMENT_LIST`, `TREE_BINFO`, `OPTIMIZATION_NODE`
  - type nodes starting at `OFFSET_TYPE` ([tree.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/tree.def:122))
  - constants starting at `VOID_CST` ([tree.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/tree.def:275))
  - declarations starting at `FUNCTION_DECL` and related `_DECL` variants ([tree.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/tree.def:384))
  - storage references such as `COMPONENT_REF`, `ARRAY_REF`, `MEM_REF`, and `TARGET_MEM_REF`
  - generic expressions, statements, SSA, loop-analysis nodes, OpenMP/OpenACC constructs, and target/optimization option nodes.

Representative structures and contracts called out by the file:

- `BLOCK` models lexical/symbol scopes and subblock nesting.
- `TREE_LIST` and `TREE_VEC` provide generic container nodes used throughout tree IR.
- `CONSTRUCTOR` stores aggregate initializers as vectors of `constructor_elt`.
- `SSA_NAME` is the middle-end SSA versioning carrier.
- `STATEMENT_LIST` is an internal statement container accessed through `tree-iterator.h` rather than directly ([tree.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/tree.def:1060)).

## Control Flow

`tree.def` participates in control flow indirectly by defining the node taxonomy that GCC front ends, gimplification, optimizers, and lowering passes switch on.

At build/preprocessor time:

1. GCC includes `tree.def` under different macro definitions to generate enums, name tables, classification tables, and range-based predicates.
2. The code ordering in the file is used to make many predicates compile down to range checks rather than sparse comparisons; the file explicitly warns that reordering degrades compiler speed in several sections.
3. The operand count metadata determines allocation shape for fixed-arity expression/reference/statement nodes and signals special handling for variable-length nodes like `CALL_EXPR`.

At runtime in the compiler pipeline, the defined codes guide traversal and transformations:

1. Front ends create specific nodes such as `INTEGER_TYPE`, `FUNCTION_DECL`, `CONSTRUCTOR`, or OpenMP directive nodes according to the contracts documented here.
2. Generic tree consumers dispatch on tree code and category to interpret node fields correctly.
3. Gimplification and optimization passes rely on codes such as `SSA_NAME`, `TARGET_MEM_REF`, `MEM_REF`, `ASSERT_EXPR`, `POLYNOMIAL_CHREC`, and OpenMP/OpenACC nodes to recognize specialized IR forms.
4. Lowering passes eventually translate many high-level nodes into simpler GIMPLE/RTL forms; comments explicitly mention special consumers such as `layout_type`, `handled_component_p`, `TREE_RANGE_CHECK` users, `ompdevlow`, and language hooks.

There is no single linear algorithm in this file, but there is a clear lifecycle contract: define code here first, then ensure the rest of GCC allocates, classifies, validates, lowers, and pretty-prints that code consistently.

## Dependencies

The file is tightly coupled to GCC tree infrastructure even though it does not include headers directly.

- It depends on macro consumers that define `DEFTREECODE` and turn this declarative list into concrete enums and tables.
- It assumes the existence of tree storage classes such as `struct tree_exp` and union-backed node storage described in comments.
- It references many accessor families and conventions defined elsewhere, such as `TREE_CODE`, `TREE_TYPE`, `TREE_CHAIN`, `TYPE_*`, `DECL_*`, `OMP_*`, `CASE_*`, `OBJ_TYPE_REF_*`, `RAW_DATA_*`, and `TREE_RANGE_CHECK`.
- It names downstream helpers and subsystems that rely on ordering or node meaning, including `tree.h` checking macros, `handled_component_p`, `layout_type`, `tree-iterator.h`, `ompdevlow`, and language-specific `tree_size` hooks.
- It embeds assumptions about language front ends and middle-end passes, for example C/C++ declarations, Ada placeholders, Fortran namelists, OpenMP/OpenACC directives, scalar-evolution nodes, and transactional/vector operations.

Because this file only declares codes, its effective dependencies are semantic rather than link-time: any consumer that pattern-matches on tree codes is coupled to the exact names, categories, ordering, and operand counts declared here.

## Integration Points

Major integration points visible from the comments:

- `tree.h` range-checking and classification macros depend on contiguous ordering for several code families, especially types and OpenMP/OpenACC nodes.
- Node allocation/layout integrates with `struct tree_exp`, union member sizing, and language hooks for language-specific nodes.
- Front ends integrate by mapping source constructs into node codes documented here:
  - C/C++ types, decls, and expressions
  - Ada discriminant/fat-pointer machinery via `PLACEHOLDER_EXPR`
  - Fortran namelists via `NAMELIST_DECL`
  - OpenMP/OpenACC directives and clauses via many `OMP_*` and `OACC_*` codes
- Middle-end integration includes:
  - SSA and CFG work through `SSA_NAME`, `CASE_LABEL_EXPR`, `STATEMENT_LIST`
  - aliasing/addressing through `MEM_REF` and `TARGET_MEM_REF`
  - scalar-evolution analysis through `SCEV_*` and `POLYNOMIAL_CHREC`
  - vectorization and target-specific lowering through wide/vector expression codes
  - exception handling via `TRY_*`, `CATCH_EXPR`, `EH_FILTER_EXPR`, `EH_ELSE_EXPR`
- Option/state propagation integrates via `OPTIMIZATION_NODE` and `TARGET_OPTION_NODE`.

An important implicit integration point is generated-name stability. The string names embedded in each `DEFTREECODE` likely feed dumps, debugging, serialization, or diagnostics; changing them can break tooling even when enum positions remain valid.

## Risks

- Ordering hazards: the file repeatedly states that code order is performance-sensitive and sometimes correctness-sensitive for range checks. Reordering entries can silently pessimize or break predicates in `tree.h`, `handled_component_p`, OpenMP range checks, and atomic code group assumptions.
- Arity/layout mismatches: an incorrect operand count changes allocated node size for `struct tree_exp`-based nodes. That can corrupt memory interpretation or produce hard-to-diagnose ICEs.
- Category misclassification: assigning the wrong `tcc_*` class would make generic accessors and validators interpret storage incorrectly.
- Incomplete cross-system rollout: adding or modifying a code here without updating printers, folders, builders, validators, gimplifiers, and lowering passes elsewhere in GCC will leave partially-supported IR that can parse but fail later.
- Language-hook gaps: comments explicitly note that language-specific exceptional/constant nodes require `tree_size` support. Omitting that hook causes malformed node allocation.
- Deprecated/internal forms: `ASSERT_EXPR` is marked deprecated and intended only as an internal IPA temporary construct; new uses outside that scope risk incompatibility with current optimizer assumptions.
- Documentation drift: because this file doubles as a semantic spec, stale comments are dangerous. Consumers may follow either the comment contract or current code behavior, and divergence is expensive to detect.
- Typographical risk already present: `OMP_INTEROP` is declared with string `"omp_inteorp"` ([tree.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/tree.def:1328)). That may be intentional legacy compatibility or a bug; changing it without checking external consumers would be risky.

## Test/Build Signals

The file itself has no standalone tests or build logic, but it emits several strong signals about how changes should be validated:

- Any edit should trigger full recompilation of tree-code consumers because this file is effectively a generated-source input.
- Fast sanity signals would come from build failures in enum/table generation, accessor macros, or switch exhaustiveness in GCC tree consumers.
- Runtime validation should emphasize compiler self-tests that exercise:
  - type/declaration creation
  - expression construction and folding
  - GIMPLE lowering and SSA handling
  - OpenMP/OpenACC parsing and lowering
  - vector and target-specific operations
  - language-specific nodes if new codes were added
- ICEs, assertion failures, malformed dumps, or misprinted tree-code names are likely early indicators of broken `DEFTREECODE` metadata.
- Because many comments describe performance-motivated ordering, benchmark or at least bootstrap/regression signals matter after any reordering, even if functional tests pass.

From this file alone, the safest conclusion is that `tree.def` changes should be treated as schema changes for GCC's tree IR and validated with broad build-plus-regression coverage rather than narrow unit tests.
