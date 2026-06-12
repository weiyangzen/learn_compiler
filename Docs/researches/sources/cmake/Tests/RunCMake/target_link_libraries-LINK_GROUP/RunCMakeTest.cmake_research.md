# Research: sources/cmake/Tests/RunCMake/target_link_libraries-LINK_GROUP/RunCMakeTest.cmake

## Purpose
Harness for `$<LINK_GROUP:...>` semantics, grouping combinations, overrides, imported targets, and rescan/cross-reference cases.

## Important APIs/Data Structures
Uses the shared RunCMake helpers plus target-specific build/check flows defined in sibling scripts and result/check fixtures.

## Control Flow
The suite configures LINK_GROUP scenarios, then companion build/check scripts inspect the produced link lines for grouping behavior and duplicate-definition handling.

## Dependencies
Depends on `RunCMake`, scenario scripts, build targets, and `*-check.cmake` / `*-result.txt` validation assets.

## Integration Points
Acts as the orchestration layer for CMake’s LINK_GROUP generator-expression regression matrix.

## Risks
Link-group behavior is platform/linker-sensitive, so subtle regressions can remain hidden until exercised on the right backend.

## Test/Build Signals
Meaningful integration signal because many cases validate actual link command structure rather than just stored properties.
