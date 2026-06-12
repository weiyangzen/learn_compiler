# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/cxx-modules-find-bmi.cmake

## Purpose
File facts: extension `.cmake`, 27 lines, 702 characters, located under `sources/cmake/Tests/RunCMake/CXXModulesCompile`.
- Provides reusable helper logic for this subset through functions such as check_for_bmi, check_for_interface, report_dirs.

## Important APIs/Data Structures
- Local functions/macros: check_for_bmi, check_for_interface, report_dirs.
- Core CMake commands observed: function, set, foreach, if, break, endif, endforeach, message, endfunction.
- Important variables flowing through the file: prefix, destination, name, ext, subdir.

## Control Flow
- Defines helper functions first and then expects callers in the same directory-local subset to invoke them in scenario scripts.
- The script uses `foreach` expansion to stamp out multiple near-identical cases, so behavior scales from one template rather than hand-authored repetitions.
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Its integration surface is primarily the configure-time side effects it contributes to the directory-local test case.

## Risks
- The main risk is silent expectation drift if sibling fixtures evolve without corresponding updates to this scenario script.

## Test/Build Signals
- Status and error messages emitted here are part of the externally compared stdout/stderr fixtures in this subset.
