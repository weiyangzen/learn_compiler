# Research: sources/gcc/gcc/sym-exec/sym-exec-expression.cc

## Purpose
`sym-exec-expression.cc` implements the concrete storage, cloning, destruction, and debug-print behavior for GCC's bit-level symbolic-expression hierarchy. The file provides the mechanics for representing constants, symbolic bits, unary complement, and binary arithmetic/bitwise expressions as heap-owned trees of `value_bit` nodes.

## Important APIs/Data Structures
- Base operations on `value_bit`: `get_type()` and `get_index()`.
- Leaf nodes: `symbolic_bit` stores an originating `tree`; `bit` stores a literal `0` or `1`.
- `bit_expression` owns `m_left` and `m_right`, exposes getters/setters, deep-copy support, and a virtual-print interface.
- Concrete expression node implementations include `bit_xor_expression`, `bit_and_expression`, `bit_or_expression`, `shift_right_expression`, `shift_left_expression`, `add_expression`, `sub_expression`, and `bit_complement_expression`.
- Every concrete node implements `copy()` by invoking a copy constructor that ultimately uses `bit_expression::copy`.

## Control Flow
- Constructors set raw child pointers and assign the corresponding `value_type` tag.
- `bit_expression::~bit_expression` recursively deletes both operands, making the expression tree owner-based rather than shared.
- `bit_expression::copy` performs deep copying of the left and right subtrees when present and propagates the node tag.
- Printing routes through `dump_file`. Leaf nodes print either the originating tree plus bit index or the literal bit value, while compound expressions print parenthesized infix forms. `bit_complement_expression` overrides printing for its unary syntax.

## Dependencies
- Includes `sym-exec-expr-is-a-helper.h`, bringing in the whole symbolic-expression type system plus GCC's `is_a` cast helpers.
- Uses GCC dump infrastructure (`dump_file`, `dump_flags`, `print_generic_expr`) inherited from the included headers.
- Symbolic leaf nodes depend on GCC `tree` values to identify the source variable/operand.

## Integration Points
- The code is a representation layer for a larger symbolic-execution subsystem. Other files can construct, copy, inspect, print, and cast nodes but evaluation logic is external.
- Ownership semantics are important for integration: once operands are attached to a `bit_expression`, that node becomes responsible for deleting them.
- The `value_type` tags set here must stay aligned with the `dyn_cast` helpers in `sym-exec-expr-is-a-helper.h`.

## Risks
- Raw ownership is the main hazard. Sharing a child between two expressions would lead to double deletion because destructors recursively free operands.
- `bit::set_val` does not enforce the documented 0/1 constraint, so callers can create invalid literal-bit states unless they self-police.
- Printing depends on global dump state and is for debugging only; it is not a stable serialization format.

## Test/Build Signals
- The primary signals are successful deep copies, correct destruction behavior, and readable dump output during symbolic-execution debugging.
- Because there is no solver logic here, many bugs would appear as memory-management or representation mismatches in higher-level symbolic-execution tests.
