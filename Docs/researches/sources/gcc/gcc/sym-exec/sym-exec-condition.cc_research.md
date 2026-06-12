# Research: sources/gcc/gcc/sym-exec/sym-exec-condition.cc

## Purpose
`sym-exec-condition.cc` implements the concrete behavior of `bit_condition`, the symbolic-execution node used to represent comparisons between bit-level expressions.

## Important APIs/Data Structures
- `bit_condition(value_bit *left, value_bit *right, tree_code code)` builds a comparison node and tags it as `BIT_CONDITION`.
- The copy constructor deep-copies the inherited operands through `bit_expression::copy`.
- `get_code()` exposes the stored `tree_code`.
- `copy()` returns a heap-allocated duplicate for polymorphic cloning.
- `print_expr_sign()` maps selected comparison opcodes to printable symbols.

## Control Flow
- Construction stores the two operand pointers, records the comparison opcode, and sets `m_type`.
- Copying delegates operand duplication to the base-class helper before copying `m_code`.
- Printing is a simple `switch` over `m_code`, rendering `>`, `<`, `==`, `!=`, or `?` for unrecognized codes.

## Dependencies
- Depends entirely on the expression hierarchy declared in `sym-exec-condition.h` and `sym-exec-expression.h`.
- Uses GCC `tree_code` values and the global dump stream facilities pulled in by the expression layer.

## Integration Points
- `bit_condition` extends the same polymorphic `value_bit`/`bit_expression` system used by the rest of the symbolic-execution representation.
- It relies on callers to supply valid ownership of operand pointers, matching the deletion semantics in `bit_expression`.

## Risks
- Unsupported or unexpected `tree_code` values do not fail loudly; they print as `?`, which is useful for debugging but can hide incomplete modeling.
- The class represents structure only. There is no evaluation or simplification logic here, so external consumers must interpret the condition semantics consistently.

## Test/Build Signals
- Build-time validation is mostly structural: the class must satisfy cloning and type-tag expectations used by the symbolic-execution subsystem.
- Dump output through `print_expr_sign` is the main debugging signal when inspecting symbolic conditions.
