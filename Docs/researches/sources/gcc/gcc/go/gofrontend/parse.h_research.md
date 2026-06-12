# Research: sources/gcc/gcc/go/gofrontend/parse.h

## Purpose
`parse.h` declares the `Parse` class used by gccgo's frontend parser. It defines the parser's public entrypoint and the internal helper surface needed to parse Go source into frontend IR while coordinating with the lexer, symbol table, and semantic objects.

## Important APIs/Data Structures
- `Parse(Lex*, Gogo*)`: binds the parser to a token source and the active frontend state.
- `void program()`: sole public parse entrypoint for a source file.
- `enum Precedence`: operator precedence levels used by `expression()`.
- `struct Range_clause`: carries parsed `for range` components.
- `struct Type_switch`: carries parsed type-switch metadata.
- `class Enclosing_var`, `Enclosing_var_comparison`, `Enclosing_vars`: model captured outer variables and their closure slot ordering.
- `typedef Names`: map used to detect duplicate parameter/result names.
- `typedef Bc_stack`: stack of `(Statement*, Label*)` pairs used to resolve unlabeled and labeled `break`/`continue`.
- Private parser routines expose the major grammar partitions: types, declarations, initialization, expressions, statements, control-flow clauses, package/import parsing, and error recovery.
- State fields: `lex_`, `token_`, `unget_token_`, `unget_token_valid_`, `is_erroneous_function_`, `gogo_`, `break_stack_`, `continue_stack_`, `enclosing_vars_`.

## Control Flow
- The header shows a recursive-descent organization: `program()` calls declaration/package/import routines; declarations dispatch to specialized handlers; statements dispatch to control-flow and simple-statement parsers; expressions descend by precedence.
- Parsing is stateful rather than functional. Token navigation is managed through `peek_token`, `advance_token`, and `unget_token`, and semantic state is stored in the `Gogo` instance plus parser-owned stacks.
- Several helper families expose specific parse pipelines:
  - Type parsing: `type`, `type_name`, `array_type`, `map_type`, `struct_type`, `pointer_type`, `channel_type`, `interface_type`.
  - Declaration/init parsing: `const_decl`, `type_decl`, `var_decl`, `function_decl`, `init_vars*`.
  - Expression parsing: `operand`, `primary_expr`, `selector`, `index`, `call`, `expression`, `unary_expr`, `composite_lit`, `function_lit`.
  - Statement/control parsing: `statement`, `simple_stat`, `if_stat`, `switch_stat`, `select_stat`, `for_stat`, break/continue/goto helpers.
- Specialized temporary structures (`Range_clause`, `Type_switch`) signal that some grammar ambiguities are resolved incrementally across multiple helper calls instead of in one monolithic function.

## Dependencies
- Forward declarations show direct coupling to `Lex`, `Gogo`, `Named_object`, `Type`, `Typed_identifier`, `Function_type`, `Block`, `Expression`, `Statement`, label and clause container types.
- STL containers in the interface (`std::set`, `std::map`, `std::vector`, `std::pair`, `std::string`) are fundamental to parser bookkeeping.
- `Location`, `Token`, `Operator`, and `Linemap` are not declared here but are required by method signatures and member initialization, so the implementation depends on the broader frontend support layer.

## Integration Points
- `Parse` is the handoff point between lexical analysis and semantic IR construction: callers provide a `Lex` and `Gogo`, and `program()` mutates compiler state through them.
- The private API indicates that parser internals construct and resolve `Type`, `Expression`, `Statement`, and `Named_object` instances directly, rather than returning a detached syntax tree.
- Break/continue stacks and closure-capture sets integrate with downstream control-flow and nested-function lowering facilities in the frontend.
- The directive helpers (`check_directives`) and embed-aware init paths show that lexer-side metadata is enforced at parse time.

## Risks
- The class has a very large private surface, which suggests low modularity: changing one helper signature can ripple through many parser paths.
- Several methods accept raw pointers and mutate caller-provided lists or out-parameters, making ownership and error-path correctness sensitive to implementation details.
- Ambiguity-resolution helpers (`simple_stat`, `type_switch`, `range_clause_*`, `qualified_ident`) indicate grammar corners where regressions are likely if signatures or invariants drift.
- The single-token pushback model (`unget_token_`) is simple but constrains parser lookahead patterns; implementation changes must preserve that assumption.

## Test/Build Signals
- As a header, it has no runtime tests or executable logic on its own.
- Build success depends on signature consistency with `parse.cc` and all dependent frontend classes.
- Useful validation signals are frontend builds plus parser-heavy regression tests that force most helper families to compile and link, especially expressions, closures, type switches, and range loops.
