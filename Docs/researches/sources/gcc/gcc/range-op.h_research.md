# Research: sources/gcc/gcc/range-op.h

## Purpose
`range-op.h` defines the abstract interface for GCC range operators and the public dispatch layer used by range propagation code. It specifies the typed overload matrix for range folding, reverse operand inference, relation deduction, overflow checks, and type compatibility, while also declaring the operator table and helper casts that expose these capabilities uniformly to callers.

## Important APIs/Data Structures
- `enum range_op_dispatch_type`: names the major dispatch categories (`DISPATCH_FOLD_RANGE`, `DISPATCH_OP1_RANGE`, etc.), documenting the kinds of operations the framework supports.
- `class range_operator`: abstract base class for per-operator semantics.
  - `fold_range` overloads cover integer, floating, pointer, and mixed-class combinations.
  - `op1_range` / `op2_range` overloads infer an operand range from the LHS range and the other operand.
  - relation APIs: `lhs_op1_relation`, `lhs_op2_relation`, `op1_op2_relation`.
  - `overflow_free_p`, `operand_check_p`.
  - protected helpers for implementers: `wi_fold`, `wi_fold_in_parts`, `wi_fold_in_parts_equiv`, multiple `op1_op2_relation_effect` overloads, `update_bitmask`, and `rv_fold`.
- `class range_op_handler`: public runtime wrapper around a single `range_operator*`.
  - constructors choose either the operator for an opcode or a default no-op operator
  - exposes the unified APIs on `vrange` arguments
  - hides discriminator-based overload selection
- `range_cast(vrange&, tree)` and `range_cast(value_range&, tree)`: convenience wrappers that perform range conversions through the `CONVERT_EXPR` operator semantics.
- Synthetic opcode macros:
  - `OP_WIDEN_MULT_SIGNED`
  - `OP_WIDEN_MULT_UNSIGNED`
  - `OP_WIDEN_MULT_SIGNED_UNSIGNED`
  - `OP_WIDEN_PLUS_SIGNED`
  - `OP_WIDEN_PLUS_UNSIGNED`
  - `RANGE_OP_TABLE_SIZE`
- `class range_op_table`: fixed-size array of `const range_operator *` with initialization hooks for integral, pointer, and floating operators.
- `wi_set_zero_nonzero_bits(...)`: external helper for bit reasoning, used by operator implementations.

## Control Flow
- Callers typically create `range_op_handler(code)` and then invoke one of its public methods with generic `vrange`/`value_range` objects.
- `range_op_handler` is responsible for determining whether an opcode has a specialized operator and, if not, falling back to the default operator object.
- The virtual overload set in `range_operator` forces concrete operator classes to opt into only the type combinations they can reason about; unsupported combinations inherit conservative defaults from `range-op.cc`.
- `range_cast` clones the input range, prepares a varying range of the destination type, optionally changes the range class, and then delegates to the `CONVERT_EXPR` operator through `range_op_handler`.
- `range_op_table` is populated by its constructor in the implementation file, after which lookup is array indexing plus assertions on bounds.

## Dependencies
- The header relies on GCC types that are defined elsewhere: `tree`, `vrange`, `value_range`, `irange`, `frange`, `prange`, `relation_kind`, `relation_trio`, `wide_int`, and `REAL_VALUE_TYPE`.
- It assumes GCC assertion macros and `MAX_TREE_CODES` are available before inclusion.
- Concrete operator classes and initialization routines are defined in implementation files such as `range-op.cc` and related range operator modules.

## Integration Points
- This header is the contract that ranger/VRP code and operator implementations both share.
- Mixed range-class support in the overload list makes it possible for a single framework to reason about integer, float, and pointer expressions.
- The synthetic opcode constants allow nonstandard operations to participate in the same dispatch table as normal tree codes.
- `range_cast` provides a common conversion path that other range code can use without hardcoding cast logic.

## Risks
- The overload matrix is broad; adding a new range class or a new mixed-kind behavior requires updating this header carefully or the framework will silently fall back to conservative defaults.
- Many APIs return `bool` to indicate support. Callers that ignore failures can mistakenly assume precision that was never computed.
- The header exposes tight coupling to GCC internal type definitions and discriminator conventions, so refactors in range class internals can ripple into this interface.
- Synthetic opcode values depend on `MAX_TREE_CODES`; table sizing and registration must stay consistent.

## Test/Build Signals
- The header itself provides no tests, but successful compilation of both the compiler and generator paths is a strong structural signal because many components depend on these declarations.
- Assertion-heavy implementations behind this interface mean checking builds will catch mismatched type combinations and invalid table access.
- Any regression in signature compatibility will show up broadly during GCC compilation because this header sits on a shared optimization path.
