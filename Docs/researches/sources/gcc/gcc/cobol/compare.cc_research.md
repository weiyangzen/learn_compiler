# Research: sources/gcc/gcc/cobol/compare.cc

## Purpose
`compare.cc` lowers COBOL relational comparisons into GCC tree expressions while preserving COBOL semantics for numeric scaling, alphanumeric padding, character encodings, figurative constants, class tests, and address comparisons.

## Important APIs/Data Structures
- `cobol_compare_relop` is the public dispatcher.
- Classification helpers `comparably_numeric` and `comparably_alpha` decide which comparison path is legal.
- Numeric helpers `digiter`, `total_digits`, `total_digits_tree`, and `type_based_on_digits` normalize decimal scaling and choose an integer type.
- Specialized paths include `numeric_compare`, `alpha_compare`, `numeric_alpha_compare`, `float_compare`, `addr_of_compare`, and `compare_class`.
- `MAX_INT128_DIGITS` is the compile-time threshold for keeping normalized numeric comparisons in native integer codegen.

## Control Flow
`cobol_compare_relop` examines the two `cbl_refer_t` operands and dispatches by semantic category. Class tests and address-of comparisons short-circuit first. Pure numeric operands try a fast integer normalization path, falling back to runtime helpers when capacities or decimal positions must be handled dynamically. Alphanumeric paths choose among direct byte/word compares, encoding-conversion helpers, or figurative-constant helpers. Mixed numeric/alphanumeric comparisons convert the numeric operand according to COBOL MOVE rules before calling dedicated runtime routines.

## Dependencies
The file depends on GCC tree construction, frontend symbol/reference types, code-generation helpers such as `gg_assign`, `gg_call`, `gg_memcmp`, `IF/ELSE/ENDIF`, and runtime conversion/comparison helpers in `libgcobol` such as `__gg__compare_string_*`, `__gg__power_of_ten`, `__gg__iconverter`, and `__gg__compare_binary_to_string`.

## Integration Points
This is the semantic comparison backend used by parser/semantic code that needs a tree form of COBOL relational operators. It integrates tightly with frontend field metadata, charmap/encoding services, and generated runtime helper calls.

## Risks
This file concentrates language-corner-case logic. Risks include wrong sign handling when signed and unsigned numerics mix, overflow in decimal normalization, mismatched encoding-conversion choices, and subtle trailing-space behavior for alphanumeric comparisons. Because some paths emit custom tree control flow while others call runtime helpers, consistency bugs can emerge between optimized and fallback cases.

## Test/Build Signals
Good signals include comparison semantics tests across numeric scales, figurative constants, mixed encodings, `ALL` literals, floating-point fields, and `ADDRESS OF`. Build-wise, the many runtime helper names are also an implicit contract: missing helpers or type mismatches would fail compilation or linking quickly.
