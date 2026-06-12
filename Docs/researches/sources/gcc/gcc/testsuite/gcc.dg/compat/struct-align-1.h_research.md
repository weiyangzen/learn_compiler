# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-align-1.h

## Purpose
Defines the family of ABI-sensitive layouts used by the struct alignment compatibility tests.

## Important APIs/Data Structures
Locally defined aggregate types include `B1_orig`, `A2_orig`, `B2_orig`, `A3_orig`, `B3_orig`, `B1_p_all`, `A2_p_all`, `B2_p_all`, `A3_p_all`, `B3_p_all`. Key macros include `DESC_orig`, `DESC_p_all`, `DESC_p_inner`, `DESC_p_outer`, `DESC_a_max`, `DESC_m_outer_p_inner`, `DESC_m_inner_p_outer`.

## Control Flow
This header is declarative. Each variant is encoded as a separate named type so sibling translation units can instantiate, pass, and return them without macro-generated ambiguity.

## Dependencies
This file has no textual includes of its own.

## Integration Points
It is a shared helper consumed by sibling files in the `struct-align` test family, not a standalone executable test.

## Risks
Attribute-driven layout changes make the file sensitive to target ABI rules, warning defaults, and backend alignment decisions.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
