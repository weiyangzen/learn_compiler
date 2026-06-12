# Research: sources/cmake/Tests/RunCMake/target_link_libraries-LINK_LANG_AND_ID/RunCMakeTest.cmake

## Purpose
Suite entry point for `$<LINK_LANG_AND_ID:...>` behavior inside `target_link_libraries(...)`, covering language-specific and compiler-id-specific selection.

## Important APIs/Data Structures
Dispatches case scripts through the shared RunCMake helpers; companion fixtures inspect results for C, C++, interface, and no-language cases.

## Control Flow
The harness configures each scenario by basename and relies on sibling outputs to encode the expected language/compiler filtering behavior.

## Dependencies
Depends on `RunCMake`, mixed-language source files, and expected result/stderr fixtures.

## Integration Points
Provides the test-suite root for LINK_LANG_AND_ID coverage in the RunCMake tree.

## Risks
Because the generator expression depends on both language resolution and compiler identity, portability issues can arise if fixtures assume too specific a backend.

## Test/Build Signals
Useful integration signal for compiler/language-conditioned link item expansion.
