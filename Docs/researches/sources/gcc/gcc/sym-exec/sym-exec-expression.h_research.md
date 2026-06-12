# Research: sources/gcc/gcc/sym-exec/sym-exec-expression.h

## Purpose
`sym-exec-expression.h` declares the bit-level symbolic-expression object model used by GCC's symbolic execution work. It represents each bit of a value as either a concrete bit, a symbolic source bit, or a composed unary/binary expression over other bits.

## Important APIs/Data Structures
- `enum value_type` is the runtime tag for every node kind: symbolic bit, literal bit, bitwise ops, shifts, arithmetic ops, complement, and condition.
- `class value_bit` is the abstract base. It stores the original bit index, the runtime tag, and virtual `copy()`/`print()` methods.
- `symbolic_bit` adds a `tree m_origin` to identify the source variable or expression.
- `bit` holds a concrete `unsigned char m_val`.
- `bit_expression` is the abstract expression base with raw `value_bit *m_left` and `value_bit *m_right`, plus a protected deep-copy helper and printable operator hook.
- Concrete subclasses are `bit_xor_expression`, `bit_and_expression`, `bit_or_expression`, `shift_right_expression`, `shift_left_expression`, `add_expression`, `sub_expression`, and `bit_complement_expression`.

## Control Flow
- The hierarchy is designed for tree construction and polymorphic traversal rather than for immediate evaluation.
- Callers construct leaves or expressions, attach operands through constructors or setters, clone trees through `copy()`, and inspect runtime kind through `get_type()` or GCC's `dyn_cast` helpers.
- `bit_complement_expression` is the only unary node in this file; it uses `m_right` as its single operand, which establishes a convention other consumers must understand.

## Dependencies
- Pulls in a large slice of GCC infrastructure: `tree.h`, `backend.h`, `hwint.h`, `gimple-pretty-print.h`, `is-a.h`, `vec.h`, `hash-map.h`, and `hash-set.h`.
- Uses `tree` for symbolic origins and GCC dump/pretty-print support for debugging.

## Integration Points
- The declaration layer is intended to be consumed by the symbolic-execution subsystem and any debugging or analysis code that needs structural access to bit-level expressions.
- `sym-exec-condition.h` extends this hierarchy with comparison nodes.
- `sym-exec-expr-is-a-helper.h` binds the `value_type` enum to GCC's `dyn_cast` infrastructure.

## Risks
- The API uses raw pointers and manual ownership, which is simple but brittle for complex expression sharing or graph-shaped symbolic states.
- The base class keeps a logical source-bit index even for derived expressions; consumers must interpret that field carefully and not assume every node's index has the same semantic weight.
- The header includes more infrastructure than the declarations strictly need, which increases coupling and rebuild cost.

## Test/Build Signals
- Type-tag consistency across this header, the implementation file, and the cast-helper specializations is a key integration signal.
- Most behavioral validation will come from symbolic-execution tests that build and manipulate expression trees rather than from direct unit tests of the declarations.
