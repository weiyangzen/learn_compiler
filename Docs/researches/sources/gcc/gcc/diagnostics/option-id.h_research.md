# Research: sources/gcc/gcc/diagnostics/option-id.h

## Purpose
`option-id.h` declares `diagnostics::option_id`, a small wrapper type used to make diagnostic-option plumbing more self-documenting than passing raw integers.

## Important APIs/Data Structures
- `struct option_id` stores one field, `int m_idx`.
- It provides a default constructor yielding `0`, an explicit integer constructor, and `operator==`.
- Comments document that the wrapped integer typically corresponds to an `OPT_*` code without introducing a direct dependency on that enum.

## Control Flow
There is no runtime control flow beyond trivial construction and comparison. The wrapper is passed through option classifiers, option managers, and sink formatting code as the identifier of the option controlling a diagnostic.

## Dependencies
This header is intentionally dependency-light and relies only on basic C++ type support.

## Integration Points
`option_id` threads through `option_classifier`, `option_id_manager`, logging helpers, and sinks that display controlling options. The default value `0` is used as a special “global/always warn” identifier in classifier and option-manager contracts.

## Risks
- Because the type is only a thin wrapper, code can still misuse arbitrary integers unless higher-level validation is applied.
- The special semantics of `0` are by convention, not enforced by the type.

## Test/Build Signals
There are no direct tests here. Stability is signaled by successful compilation across the many diagnostics components that now prefer `option_id` over raw ints.
