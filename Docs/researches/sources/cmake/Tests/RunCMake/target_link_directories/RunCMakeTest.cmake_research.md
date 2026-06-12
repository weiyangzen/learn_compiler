# Research: sources/cmake/Tests/RunCMake/target_link_directories/RunCMakeTest.cmake

## Purpose
Harness for `target_link_directories(...)` propagation, generator expressions keyed on link language, and CMP0099 policy behavior.

## Important APIs/Data Structures
Uses `run_cmake_target(...)` plus `RunCMake_TEST_OUTPUT_MERGE`, binary-dir reuse, and verbose builds to collect link directory ordering evidence.

## Control Flow
After gating on generators that expose readable link lines, it runs generator-expression cases, builds representative executable targets, and then runs NEW and OLD CMP0099 policy configurations.

## Dependencies
Depends on `RunCMake`, sibling scenario scripts, real compile/link sources, and result/check fixtures that interpret the emitted commands.

## Integration Points
Transforms link-directory configuration snippets into build outputs that companion check scripts compare against expected directory ordering.

## Risks
Generator-specific availability means a change can go unobserved on limited CI matrices if no Makefiles/Ninja-like runner is present.

## Test/Build Signals
Meaningful build-backed coverage because the suite validates actual linker invocations instead of only cached target properties.
