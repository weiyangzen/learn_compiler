# Research: sources/coccinelle/engine/asttomember.ml

## Purpose
A translator that extracts membership predicates or must-have subpatterns from semantic-patch rules. It helps the engine compute cheaper preconditions and commonalities before full matching.

## Important APIs/Data Structures
- Core helpers include `contains_modif`, `contains_constant`, `strip`, `find_commonalities`, `statement_list`, `statement`, `top_level`, and the exported `asttomember` wrapper.
- Visible OCaml definitions and type/module names include `mcode`, `no_mcode`, `contains_modif`, `bind`, `option_default`, `do_nothing`, `annotated_decl_bef`, `rule_elem`, `res`, `recursor`, `contains_constant`, `ident`, `expr`, `print_info`, `strip`, `inh`, `inh_pos`, `do_absolutely_nothing`, `decl_or_field`, `annotated_decl`.

## Control Flow
The module begins by detecting modifications and constants through visitor-based scans, strips irrelevant syntax from rule elements, computes conjunctions/disjunctions of required terms, walks statements and top-level forms recursively, and finally exposes `asttomember`/`asttomemberz` to produce lists of `Lib_engine.Match` predicates.

## Dependencies
- It relies on `Ast_cocci`, `Visitor_ast`, `Ast_ctl`, `Lib_engine`, and `Common` set operations to normalize and combine rule fragments.

## Integration Points
The file integrates with Coccinelle's core OCaml engine, either as a public interface, an internal translator/checker, or a build hook for that library.

## Risks
Engine modules rely on shared AST invariants, global flags, and cross-module assumptions; subtle upstream AST or control-flow changes can break correctness without obvious local errors.

## Test/Build Signals
Build confidence comes from successful OCaml compilation into the engine library and from broader `spatch` regression suites that exercise the exported translators and checkers transitively.
