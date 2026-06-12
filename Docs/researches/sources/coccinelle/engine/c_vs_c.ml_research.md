# Research: sources/coccinelle/engine/c_vs_c.ml

## Purpose
A structural comparison and merge module for C AST fragments, focused especially on type equality and compatibility. It provides the machinery used when the engine has to compare two C-side representations rather than a semantic patch against C code.

## Important APIs/Data Structures
- The important entry points are `eq_type`, `merge_type`, `eq_type2`, `merge_type2`, and `subexpression_of_expression`, with `module C_VS_C` and `module XEQ` providing the generic comparison framework underneath.
- Visible OCaml definitions and type/module names include `return`, `fail`, `option`, `same_name`, `sa`, `sb`, `same_s`, `same_name_val`, `inia`, `inib`, `fullType`, `compare_attr`, `sattra`, `sattrb`, `iix`, `opt`, `get_option`, `ea`, `eb`, `bx`.

## Control Flow
The file defines a generic comparison functor `C_VS_C` over a small monadic interface, then instantiates it as `EQ` for optional-success matching. Recursive functions like `fullType` and `typeC` walk qualifiers, attributes, named types, arrays, functions, enums, structs, and templates, while `subexpression_of_expression` uses a C visitor to search for a nested expression.

## Dependencies
- It opens `Common` and `Ast_c` and depends on `Lib_parsing_c` and `Visitor_c` helpers to normalize AST nodes during comparison.
- The module directly opens or refers to engine-side modules such as `Common`, `Ast_c`.

## Integration Points
The file integrates with Coccinelle's core OCaml engine, either as a public interface, an internal translator/checker, or a build hook for that library.

## Risks
Engine modules rely on shared AST invariants, global flags, and cross-module assumptions; subtle upstream AST or control-flow changes can break correctness without obvious local errors.

## Test/Build Signals
Build confidence comes from successful OCaml compilation into the engine library and from broader `spatch` regression suites that exercise the exported translators and checkers transitively.
