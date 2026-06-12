# Research: sources/gcc/gcc/sym-exec/sym-exec-condition.h

## Purpose
`sym-exec-condition.h` declares the condition-specific extension of GCC's symbolic bit-expression hierarchy. It provides the status enum for condition reasoning and the `bit_condition` node used to represent relational operations between symbolic or concrete bit values.

## Important APIs/Data Structures
- `enum condition_status` defines four coarse outcomes: `CS_NO_COND`, `CS_TRUE`, `CS_FALSE`, and `CS_SYM`.
- `class bit_condition : public bit_expression` stores a `tree_code m_code` identifying the relational operator.
- Public methods are the constructor, copy constructor, `get_code()`, and polymorphic `copy()`.
- `print_expr_sign()` is the private hook that customizes how the inherited `bit_expression::print()` renders the operator.

## Control Flow
- The header suggests normal use within the wider expression tree: create a `bit_condition`, access or copy it through `value_bit` polymorphism, and rely on virtual printing from the base class.
- `condition_status` is not consumed within this header, but it indicates that some higher-level symbolic executor classifies conditions as absent, concrete true/false, or still symbolic.

## Dependencies
- Includes `sym-exec-expression.h`, so it inherits the entire bit-expression type system and GCC dump/tree dependencies from that layer.
- Relies on `tree_code` from GCC tree internals.

## Integration Points
- The declaration fits into the same `dyn_cast` ecosystem as the rest of the symbolic-expression nodes, with helper specializations provided separately in `sym-exec-expr-is-a-helper.h`.
- Higher-level symbolic execution logic can use `condition_status` alongside `bit_condition` nodes to distinguish solved and unsolved predicates.

## Risks
- The header defines representation, not semantics. Consumers could disagree on which `tree_code`s are valid or how to evaluate them unless the surrounding subsystem is disciplined.
- Ownership remains raw-pointer based through the inherited `bit_expression` API, so misuse can lead to double deletes or leaks.

## Test/Build Signals
- Compile-time integration with the expression hierarchy is the primary signal here.
- Any future extension of comparison kinds would need matching updates in printing and cast helpers, so failures may appear as incomplete dumps rather than compiler errors.
