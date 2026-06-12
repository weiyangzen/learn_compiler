# Research: sources/coccinelle/parsing_c/lib_parsing_c.mli

## Purpose
This interface defines the reusable parsing utility surface: AST abstraction helpers, inherited-metadata stripping variants, info extractors, range calculators, and a few statement/parameter convenience functions.

## Important APIs/Data Structures
- The `al_*`, `al_inh_*`, `semi_al_*`, and `real_al_*` families expose multiple normalization policies for expressions, declarations, statements, types, parameters, and whole programs.
- `extract_info_visitor` and the large `ii_of_*` family expose generic and specialized source-info extraction.
- `max_min_ii_by_pos`, `info_to_fixpos`, `max_min_by_pos`, `lin_col_by_pos`, `min_pinfo_of_node`, and `range_of_origin_ii` expose position/range utilities.
- `names_of_parameters_in_def` and `stmt_elems_of_sequencable` provide targeted AST accessors.

## Control Flow
- The interface suggests a layered workflow: normalize ASTs when matching, extract infos from normalized or raw trees, then derive ranges or parameter names.
- The presence of both visitor constructors and concrete helpers indicates callers can either use prepackaged traversals or build on the same visitor mechanism.

## Dependencies
- References `Ast_c`, `Visitor_c`, `Control_flow_c`, and `Ast_cocci`.
- The breadth of signatures shows the module spans syntax, control-flow nodes, and source-location metadata.

## Integration Points
- Parsing, matching, unparsing, and control-flow phases can all rely on these helpers without duplicating visitor logic.
- `includes_cache.ml` and `parsing_hacks.ml` already fit the intended reuse pattern.

## Risks
- The interface is large and somewhat low-level, so downstream code can become tightly coupled to current AST representation details.
- Multiple similar helpers increase the risk of inconsistent caller behavior.

## Test/Build Signals
- Strong static typing across many AST node kinds is the main build-time signal.
- No direct tests or diagnostics are defined in the interface.
