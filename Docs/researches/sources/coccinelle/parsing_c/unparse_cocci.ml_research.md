# Research: sources/coccinelle/parsing_c/unparse_cocci.ml

## Purpose
`unparse_cocci.ml` pretty-prints SmPL/Coccinelle AST fragments, both for rule generation and for embedding plus/context code into C output. It understands SmPL-specific constructs such as disjunctions, metavariables, dots, whencodes, before/after placement, and mixed C/SmPL token emission with newline hints.

## Important APIs/Data Structures
- `exception CantBeInPlus`
  Raised when a construct that is valid in a full SmPL rule is not legal in generated plus code.
- `type pos = Before | After | InPlace`
  Directs how inserted fragments are positioned relative to surrounding tokens.
- `type nlhint = StartBox | EndBox | SpaceOrNewline of string ref`
  Carries formatting hints consumed by `unparse_c.ml` during final layout.
- `pp_list_list_any`
  The exported driver:
  - accepts a metavariable environment list,
  - a collection of output callbacks for SmPL text, raw C infos, spaces, arity markers, barriers, indent/unindent, and eat-space markers,
  - a `generating` flag, list-of-list `Ast_cocci.anything`, and `pos`.
- Internal helpers of note:
  - `mcode` renders tokens according to SmPL mcode kind (`MINUS`, `CONTEXT`, `PLUS`) and generation mode.
  - `lookup_metavar`/`handle_metavar` resolve bindings from `Ast_c.metavars_binding`.
  - `pretty_print_c = Pretty_print_c.mk_pretty_printers ...` supplies fallback printers for bound C values.
  - Mutually recursive printers cover identifiers, expressions, types, declarations, fields, directives, statements, rules, and tagged `anything` nodes.

## Control Flow
1. `pp_list_list_any` selects the first environment, invokes `do_all`, then repeats with additional environments if present, adjusting placement from `InPlace` to `After`.
2. `do_all` builds local printing primitives around the callback bundle, including `print_string`, `force_newline`, and a `Pretty_print_c` instance for printing bound C values.
3. `mcode` is the core dispatcher:
   - transformation mode (`generating = false`) prints concrete code/comments around original line/column data;
   - generation mode emits `-`, `+`, `++`, context before/after streams, and attached positions.
4. Recursive printers walk the `Ast_cocci` AST:
   - `ident`, `expression`, `fullType`, `declaration`, `field`, `directive`, `statement`, `rule_elem`, etc.
   - metavariable nodes delegate to `handle_metavar`, which either replays bound C fragments through `Pretty_print_c` or errors on missing bindings outside generation mode.
   - dots/disjunction/nesting nodes are only accepted when generating, often via `nest_dots` and `print_disj_list`.
5. `pp_any` handles `Ast.anything` tags, giving the module a generic way to print heterogeneous SmPL/C fragments stored in replacement streams or nested annotations.
6. The tail of `do_all` manages newline/space policy between lists of `anything`, using `before` placement to decide whether to force newlines around inserted material.

## Dependencies
- `Common` for utility combinators and option/list printing.
- `Ast_cocci` as the primary AST and token/mcode source.
- `Ast_c` for bound metavariable value types (`MetaExprVal`, `MetaTypeVal`, etc.).
- `Pretty_print_c` for rendering bound C AST fragments back to text.
- `Ast.get_*`/`Ast.unwrap*` accessors pervasively shape the traversal.

## Integration Points
- `unparse_c.ml` calls `pp_list_list_any` from `expand_mcode` to render plus/context streams attached to C tokens; the `nlhint` values exported here are consumed later by C spacing/newline passes.
- `unparse_hrule.ml` uses the same entry point to print synthesized rule bodies.
- Metavariable environments produced by matching/substitution phases flow into `handle_metavar`, so this module is the text-level bridge from semantic matches to emitted SmPL/C code.
- Callback-based output allows embedding into different contexts:
  - direct SmPL rule text,
  - token synthesis for C output,
  - custom barriers/indent hooks.

## Risks
- The module encodes a large grammar by hand using mutually recursive printers; missing a new AST constructor upstream will surface as runtime failure rather than graceful degradation.
- Precedence handling in `expression` mixes SmPL operators with bound `Ast_c` expressions. Incorrect precedence tables or mismatched parenthesization can change semantics.
- Many branches rely on `generating` mode to permit/forbid syntax; using the wrong mode can trigger `CantBeInPlus` or produce malformed rule text.
- Metavariable printing assumes binding types are exact. Mistyped environments fail hard.
- Formatting policy is deliberately split with `unparse_c.ml`; newline hints here are only useful if the downstream token pipeline preserves and interprets them correctly.

## Test/Build Signals
- The `.mli` signature constrains the exported surface, but most behavior is exercised only at runtime.
- Good validation targets include:
  - plus/minus/context rendering,
  - bound metavariable substitution for each major kind,
  - precedence-sensitive expressions,
  - dots, whencode, nested constructs, and disjunction/conjunction forms,
  - embedding inside `unparse_c.ml` and `unparse_hrule.ml`.
- Numerous `failwith`, `Impossible`, and `CantBeInPlus` paths act as runtime diagnostics when unsupported AST shapes or bindings appear.
