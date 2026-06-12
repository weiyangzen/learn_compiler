# Research: sources/cmake/Tests/RunCMake/target_link_libraries-LINK_LANGUAGE/RunCMakeTest.cmake

## Purpose
Suite entry point for `$<LINK_LANGUAGE:...>` handling inside `target_link_libraries(...)`, including bad usage and mixed-language error paths.

## Important APIs/Data Structures
Uses the shared RunCMake dispatcher to configure scenario scripts that compile mixed C/C++ targets and inspect language-specific link behavior.

## Control Flow
The harness runs named scenarios in order, letting each sibling file define whether the expected outcome is a configure error or a built target with specific link semantics.

## Dependencies
Depends on `RunCMake`, sibling source files, and result/stderr fixtures for language-selection diagnostics.

## Integration Points
Connects link-language generator-expression scenarios to the standard RunCMake execution model.

## Risks
Language inference is sensitive to enabled languages and target composition, so small changes in scaffolding can shift which linker language gets selected.

## Test/Build Signals
Good regression signal for language-selection diagnostics and mixed-language command generation.
