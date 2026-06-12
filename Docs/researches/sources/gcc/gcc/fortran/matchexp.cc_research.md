# Research: sources/gcc/gcc/fortran/matchexp.cc

## Purpose
`matchexp.cc` implements expression parsing for the GNU Fortran front end. It recognizes primary expressions, conditional expressions, intrinsic operators, user-defined operators, and the precedence/associativity ladder that produces `gfc_expr` trees for later semantic resolution.

## Important APIs and Data Structures
- Public entry points:
  `gfc_match_defined_op_name`, `gfc_get_parentheses`, and `gfc_match_expr`.
- Internal parser stages:
  `match_conditional`, `match_primary`, `match_level_1` through `match_level_5`, `match_mult_operand`, `match_add_operand`, `match_and_operand`, `match_or_operand`, and `match_equiv_operand`.
- Operator helpers:
  `match_defined_operator`, `next_operator`, and `match_add_op`.
- Core structures:
  `gfc_expr`, `gfc_user_op`, `gfc_intrinsic_op`, and `locus`.
- Expression-building functions from other front-end code are used heavily:
  `gfc_get_operator_expr`, `gfc_get_conditional_expr`, `gfc_power`, `gfc_add`, `gfc_subtract`, `gfc_multiply`, `gfc_divide`, `gfc_concat`, `gfc_eq`, `gfc_lt`, `gfc_and`, `gfc_or`, `gfc_eqv`, `gfc_neqv`, `gfc_not`, `gfc_uplus`, and `gfc_uminus`.

## Control Flow
- Parsing is recursive-descent with explicit precedence levels.
- `gfc_match_defined_op_name` validates `.name.` syntax, rejects reserved intrinsic-like names such as `and`, `eq`, `true`, and `false`, and restores the locus on non-commit failures.
- `match_primary` tries literal constants, array constructors, and rvalues before falling back to parenthesized expressions. Parenthesized non-conditional expressions are wrapped with `INTRINSIC_PARENTHESES` via `gfc_get_parentheses`.
- `match_conditional` parses the Fortran 2023 `a ? b : c` form, checks standards support, and recurses on the false branch to preserve right associativity.
- `match_level_1` handles optional leading user-defined unary operators and a primary expression.
- Levels 2 through 5 implement precedence:
  exponentiation and GNU unary-extension handling, multiplication/division, addition/subtraction, concatenation, relational comparisons, logical NOT/AND/OR, then EQV/NEQV.
- `gfc_match_expr` sits at the top and chains level-5 expressions with user-defined binary operators, yielding the final expression tree.
- Failure paths consistently free partially built expressions before returning `MATCH_ERROR`.

## Dependencies
- Direct includes:
  `gfortran.h`, `arith.h`, and `match.h`.
- It relies on generic token matching from `match.h`, scanner state in `gfc_current_locus`, diagnostic helpers, standard-notification helpers, and arithmetic/expression constructors supplied elsewhere in the front end.
- The file delegates literal, variable, and array-constructor recognition to other parser components through functions like `gfc_match_literal_constant`, `gfc_match_array_constructor`, and `gfc_match_rvalue`.

## Integration Points
- Statement parsers in `match.cc`, declarations, and initializer handling use `gfc_match_expr` to obtain expression subtrees.
- `arith.h` and the expression-building helpers define the semantic node constructors that this file wires together.
- Later resolution passes depend on the exact shape built here, especially `INTRINSIC_PARENTHESES`, user-defined operator nodes, and conditional-expression nodes.
- Standards diagnostics emitted here affect parser-visible behavior even before semantic resolution.

## Risks
- Operator precedence and associativity bugs are easy to introduce because the implementation is hand-layered and partially extended beyond the standard grammar.
- The GNU extension for unary operators after arithmetic operators rewrites the standard grammar; changing that logic can affect accepted source and warning/error behavior.
- Conditional expression parsing is recursive and standard-gated, so mistakes can leak memory or mis-handle nesting.
- Parentheses are semantically significant here because the file intentionally preserves them with a synthetic operator node in most cases.
- Error handling must free partial trees consistently; otherwise malformed expressions can leak parser allocations.

## Test/Build Signals
- No standalone build machinery exists here; correctness is validated by front-end compilation plus parser/semantics tests that cover expression grammar.
- Good regression targets include:
  user-defined operator names, precedence across arithmetic/string/logical operators, conditional expressions, unary-operator extensions, and preservation of parenthesized entities.
- Exact diagnostics matter for malformed expressions because this file emits syntax and standards messages directly.
