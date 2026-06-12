# Research: sources/cmake/Source/cmCustomCommand.h

## Purpose
Defines the in-memory model for a custom build command. It captures both command payload and generator-relevant metadata such as terminal usage, depfiles, and policy state.

## Important APIs/Data Structures
Important structures are `cmCustomCommand`, `cmImplicitDependsList`, and `cmCustomCommandLines`. Public APIs cover outputs, byproducts, dependencies, command lines, backtrace, implicit dependencies, jobserver/job-pool settings, command-list expansion, depfiles, associated target/role, codegen status, and custom-command policy accessors.

## Control Flow
The object is configured incrementally by command-parsing code and later consumed read-only by generators. `RecordPolicyValues` freezes the surrounding policy snapshot so evaluation later in generation does not depend on current directory state.

## Dependencies
Includes command-line and listfile-backtrace types plus `cmPolicies`. The class deliberately stores plain strings, vectors, and booleans rather than generator-specific structures.

## Integration Points
This is the central handoff object between listfile command implementations like `add_custom_command` and backend-specific rule emission. It also feeds `cmCustomCommandGenerator`, which expands generator expressions and resolves tool locations.

## Risks
The class surface is broad and accumulates features over time, so new fields can easily be omitted from copy/move or downstream-consumption logic. Macro-generated policy members also create hidden coupling to the policy list in `cmPolicies.h`.

## Test/Build Signals
Header-level API drift is immediately visible across many command and generator translation units. End-to-end tests are needed to prove that stored flags actually change emitted build rules as intended.
