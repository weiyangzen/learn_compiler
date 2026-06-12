# Research: sources/gcc/gcc/range-op-mixed.h

## Purpose
This header declares the mixed-mode range-operator family used by GCC value-range propagation. It centralizes common inline helpers and the class interfaces for integer, pointer, and floating operators that share the `range_operator` virtual API.

## Important APIs/Data Structures
- Utility declarations: `update_known_bitmask(...)`, `minus_op1_op2_relation_effect(...)`, and `get_bool_state(...)`.
- Inline helpers: `wi_includes_zero_p`, `wi_zero_p`, `empty_range_varying`, and `relop_early_resolve`.
- `enum bool_range_state { BRS_FALSE, BRS_TRUE, BRS_EMPTY, BRS_FULL }`: normalizes boolean LHS interpretation for reverse range reasoning.
- Large operator class set built on `range_operator`, including relational operators (`operator_equal`, `operator_not_equal`, `operator_lt`, `operator_le`, `operator_gt`, `operator_ge`), structural operators (`operator_identity`, `operator_cst`, `operator_cast`, `operator_view`), arithmetic operators (`operator_plus`, `operator_minus`, `operator_mult`, `operator_negate`, `operator_abs`), pointer-aware operators (`operator_addr_expr`), bitwise operators, and min/max operators.
- `cross_product_operator`: abstract helper for integer cross-product reasoning in multiplication-like operators.

## Control Flow
This file contains declarations and a few shared inline decisions rather than full algorithm bodies. The key control-flow contribution is in the inline helpers: `empty_range_varying` forces undefined operands to produce varying results, and `relop_early_resolve` uses known operand relations from `relation_trio` to short-circuit comparisons before more expensive range reasoning runs. The operator class declarations then define the polymorphic surface that the `.cc` files implement.

## Dependencies
- Assumes the surrounding compilation unit has access to GCC range classes (`vrange`, `irange`, `prange`, `frange`), tree/type metadata, and relation helpers.
- Interfaces directly with `range_operator` and `relation_trio`, so this header is part of the core range-analysis abstraction layer.
- Uses `wide_int` helpers and type predicates for zero testing and bound construction.

## Integration Points
- `range-op-float.cc` includes this header and implements the floating specializations declared here.
- `range-op-ptr.cc` implements the pointer-oriented overloads and helpers declared here.
- Other range-op implementation files in GCC can share these declarations so the operator table exposes a consistent polymorphic interface across scalar domains.

## Risks
- Because this header concentrates many virtual interfaces, signature drift between declarations and implementations would break large parts of range analysis.
- Inline helpers like `relop_early_resolve` encode semantics reused across many operators; subtle changes can have broad propagation effects.
- The breadth of supported overloads increases the chance of partially implemented operator families where unsupported combinations silently return conservative results.

## Test/Build Signals
- Successful compilation across multiple operator implementation files is the main immediate signal because this header defines the shared virtual contract.
- The declared classes are exercised indirectly by implementation selftests such as those in `range-op-float.cc` and by the wider GCC VRP/CCP test suite.
