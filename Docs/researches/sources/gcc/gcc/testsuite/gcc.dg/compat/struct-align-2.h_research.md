# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-align-2.h

## Purpose
Defines the family of ABI-sensitive layouts used by the struct alignment compatibility tests.

## Important APIs/Data Structures
Locally defined aggregate types include `epoll_event_orig`, `epoll_event_structmax`, `epoll_event_struct4`, `epoll_event_struct8`, `epoll_event_data4`, `epoll_event_data8`, `epoll_event_p`, `epoll_event_pstruct4`, `epoll_event_pstruct8`, `epoll_event_pdata4`. Key macros include `DESC_orig`, `DESC_structmax`, `DESC_struct4`, `DESC_struct8`, `DESC_data4`, `DESC_data8`, `DESC_p`, `DESC_pstruct4`, `DESC_pstruct8`, `DESC_pdata4`.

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
