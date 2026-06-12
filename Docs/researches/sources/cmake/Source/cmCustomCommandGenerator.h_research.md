# Research: sources/cmake/Source/cmCustomCommandGenerator.h

## Purpose
Declares the generator-phase wrapper around `cmCustomCommand`. It presents a configuration-specific view of a custom command after generator-expression and tool-location resolution.

## Important APIs/Data Structures
Important members include cached `CommandLines`, `Outputs`, `Byproducts`, `Depends`, `Utilities`, and `EmulatorsWithArguments`. Public APIs expose the constructor, `GetNumberOfCommands`, `GetCommand`, `AppendArguments`, `GetComment`, depfile queries, and configuration getters.

## Control Flow
Instances are constructed from a raw `cmCustomCommand`, a chosen config, and a `cmLocalGenerator`. After construction, callers treat the object as an immutable adapter that answers questions needed during backend rule emission.

## Dependencies
Depends on `cmCustomCommandLines`, listfile backtrace types, `cmLocalGenerator`, and `cmCustomCommand`. It also accepts an optional callback for custom internal-depfile computation.

## Integration Points
Backend generators use this class to avoid duplicating custom-command expansion logic. The `Utilities` set gives higher layers the target-level dependencies implied by generator expressions and executable-command substitution.

## Risks
Because the class caches expanded state, callers must rebuild it if relevant config or target context changes. The surface mixes raw command access with generator-specific derived data, so misuse can bypass the intended normalized path.

## Test/Build Signals
Most correctness is exercised indirectly by generator output tests. Constructor signature changes or altered depfile semantics would force broad downstream compile or behavior updates.
