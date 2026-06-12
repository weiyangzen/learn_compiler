# Research: sources/gcc/gcc/genmatch.cc

## Purpose
`genmatch.cc` is GCC’s large pattern-language compiler for fold/match rules. It reads match-and-simplify descriptions, parses them into an AST, lowers the patterns, builds a merged decision tree, and emits generated matching/simplification code for either GIMPLE or GENERIC IL. It can write directly to `stdout` or split generated output across multiple files plus a generated header.

## Important APIs/data structures
The file defines its own front-end and intermediate representation on top of libcpp and GCC utility types.

Key identifier classes are `id_base` and subclasses such as `operator_id`, `fn_id`, `predicate_id`, and `user_id`. These live in the `operators` hash table and model built-in tree codes, builtin/internal functions, predicates, and user-defined iterator/operator-list aliases.

The pattern AST is built from `operand` subclasses:

- `predicate` for named match predicates.
- `expr` for tree/function/operator expressions.
- `c_expr` for embedded C/C++ condition or helper code.
- `capture` for `@`/`@@` capture references.
- `if_expr` and `with_expr` for transform-side control structure embedding.

A complete rule is represented by `class simplify`, which stores the match operand, result operand, duplicated outer `if`/`for` context, capture-id mapping, and whether the rule came from `simplify` or `match`.

Code-generation selection is built around the decision-tree model:

- `dt_node` as the generic tree node.
- `dt_operand` for operand/match/true test nodes.
- `dt_simplify` for leaf simplification actions.
- `decision_tree` as the owning container and insertion/generation facade.

The parser itself is `class parser`, driven by libcpp token APIs. Global state also includes `line_table`, `header_file`, `dbg_line_numbers`, `verbose`, and helper diagnostics/ggc stubs needed by instantiated GCC containers.

## Control flow
`main` parses CLI options to choose GIMPLE vs GENERIC mode, optional header/include outputs, verbosity, input, and output files. It initializes libcpp (`cpp_create_reader`, callbacks, include path), seeds the operator/function tables from `tree.def`, `builtins.def`, and `internal-fn.def`, and then constructs `parser p(r, gimple)`.

`parser` repeatedly reads outer forms with `parse_pattern()`. Supported top-level forms are `simplify`, `match`, `for`, `if`, `define_predicates`, and `define_operator_list`. Parsing builds AST nodes with capture tracking, validates operator/predicate usage, and rewrites special constructs such as `@@` value matches in `finish_match_operand()`.

After parsing, `main` processes user predicates first, then top-level simplifiers:

1. Lower pattern ASTs with `lower(...)`, including expansion of `for` substitutions and commutative variants.
2. Optionally dump lowered patterns/decision trees when `verbose == 2`.
3. Insert each lowered rule into a `decision_tree`.
4. Emit predicate bodies or the main simplifier code from the decision tree.

Decision-tree insertion deduplicates compatible tests across patterns while preserving ordering barriers via `DT_TRUE` nodes and per-pattern `for_id` tracking. Generation walks the tree to emit matching code and leaf transforms, with specialized paths for GIMPLE vs GENERIC semantics.

Finally, `main` writes dump-log definitions, closes output files/header guards, destroys the cpp reader, and deletes the operator table.

## Dependencies
The file depends heavily on GCC front-end support headers plus libcpp for tokenization and location mapping. It also relies on GCC hash tables, ordered hash maps, and numerous tree/diagnostic definitions introduced indirectly through seeded tables like `tree.def`, `builtins.def`, and `internal-fn.def`.

It does not itself define the semantics of GIMPLE/GENERIC folding helpers; instead it emits code that includes `gimple-match-head.cc` or `generic-match-head.cc` and additional generated declarations via `write_header_includes` and `write_header_declarations`.

## Integration points
`genmatch.cc` sits at the center of GCC’s declarative fold-rule pipeline. Its outputs integrate with:

- Generated matcher/simplifier translation units for GIMPLE or GENERIC.
- Generated headers referenced by those translation units.
- Predicate helper generation for named `match` rules.
- Debug dump support through generated dump-log definitions.

Upstream integration happens through libcpp preprocessing, seeded operator/function namespaces, and the match description input file. Downstream integration happens through generated source files that are compiled into GCC folding infrastructure.

## Risks
This file packs parsing, lowering, deduplication, and code emission into one large generator, so invariants span many phases. Capture handling is especially subtle: `@@` value-match rewriting, internal capture IDs, and duplicate/unknown capture diagnostics all must stay consistent for correct tree sharing and generated comparisons.

Decision-tree merging is order-sensitive. `find_node()` deliberately refuses some merges when `DT_TRUE` nodes act as barriers, warning at verbose levels. Changes here can introduce silent semantic reordering between overlapping patterns.

Embedded `c_expr` blocks are powerful but risky because they preserve user-supplied code for later emission while imposing only limited structural checks, such as banning `return`. Incorrect assumptions about side effects or captured values can surface only in generated code.

The generator also supports split output/header coordination. Incorrect `--header` / `--include` combinations or mismatched include naming would break generated compile units even if parsing succeeds.

## Test/build signals
Strong signals of healthy behavior include:

- Successful libcpp parsing of the input rule file.
- No fatal diagnostics from `parse_pattern`, capture validation, or lowering.
- Optional verbose dumps that show a coherent lowered rule set and decision tree.
- Generated source/header files containing the expected include preamble, predicate functions, and main simplifier body.

Because this file generates C++ code rather than executing rules directly, the final validation step is downstream compilation of the emitted match files for the selected IL mode. Decision-tree deduplication warnings and duplicate-pattern warnings are useful intermediate quality signals even when generation still succeeds.
