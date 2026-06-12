# Research: sources/coccinelle/parsing_cocci/ast_cocci.ml

## Purpose
`ast_cocci.ml` implements the core semantic-patch AST used after parsing. It defines nearly all structural types for rules, statements, expressions, metavariables, constraints, dependencies, and token metadata, then provides constructors, accessors, printers, and traversal utilities that other parsing passes rely on.

## Important APIs/Data Structures
The dominant data structures are `'a wrap`, `'a mcode`, `rule`, `top_level`, `statement`, `rule_elem`, `expression`, `fullType`, `metavar`, and the generic constraint type `'expression generic_constraints`. Utility APIs include wrapping/access helpers (`rewrap`, `unwrap`, `get_*`, `set_*`), meta constructors (`make_meta_rule_elem`, `make_meta_id`, `make_meta_type`, `make_term`, `make_mcode`), stringification helpers (`string_of_*`), full-type traversals (`fullType_map`, `fullType_fold`, `fullType_iter`), and constraint traversals/transforms (`cstr_fold`, `cstr_iter`, `cstr_map`, `cstr_push_not`, `cstr_meta_names`, `prepare_merge_variables`).

## Control Flow
Most of the file is declarative type definition, but the executable logic clusters in three areas. First, wrapper utilities preserve positional and free-variable metadata while rebuilding nodes. Second, type and constraint traversal helpers walk deeply nested semantic structures using transformer records, allowing focused rewrites without duplicating recursion logic. Third, helper constructors and stringifiers provide normalized node creation and lightweight rendering for diagnostics or downstream preprocessing.

## Dependencies
The implementation references `Common` utilities, `Regexp.regexp`, and the AST types themselves. From the listed files, it is the principal dependency target for `ast0toast`, `check_meta`, and `cleanup_rules`, all of which import its variants and helper functions. The file also assumes a broader ecosystem of visitors and free-variable collectors that can consume its types.

## Integration Points
This is the central data model for the `parsing_cocci` subset. `ast0toast` populates these nodes, `check_meta` validates parser-side metavariable usage against their semantic declarations, and `cleanup_rules` prunes semantic rules after dependency analysis. Any change here cascades across signatures, pattern matches, visitor code, and serialization or unparsing layers.

## Risks
The AST surface is large and tightly coupled: many downstream passes perform exhaustive matches, so adding or reshaping constructors is high-risk. Metadata-rich wrappers also raise consistency risks because callers must preserve fields like `free_vars`, `constraints`, `pos_info`, `safe_for_multi_decls`, and `iso_info` when rebuilding nodes. The generic transformer APIs are powerful but easy to misuse if a caller assumes unchanged subterms are automatically preserved in `cstr_map`, which the comment explicitly says is not true.

## Test/Build Signals
The file’s size and breadth make it a compilation hub. It includes several comments documenting precise semantic expectations, such as `typeC_of_fullType_opt` shape checks and `cstr_map` dropping untransformed expressions, which are signals that regression coverage should focus on AST-preserving rewrites and metadata propagation. There are no inline tests, so confidence must come from broad integration builds and semantic-patch execution tests.
