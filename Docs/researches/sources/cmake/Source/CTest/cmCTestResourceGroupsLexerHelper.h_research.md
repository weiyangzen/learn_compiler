# Research: sources/cmake/Source/CTest/cmCTestResourceGroupsLexerHelper.h

## Purpose
This header declares the small stateful helper object used by the generated resource-groups lexer to build structured `RESOURCE_GROUPS` requirements.

## Important APIs/Data Structures
- `Output` is a referenced `std::vector<std::vector<cmCTestTestHandler::cmCTestTestResourceRequirement>>`, modeling processes and their per-process resource requests.
- Public mutators are `SetProcessCount`, `SetResourceType`, `SetNeededSlots`, `WriteRequirement`, and `WriteProcess`.
- `ParserType` is an empty tag type, likely used by generated parser glue.
- `YY_EXTRA_TYPE` is defined as `cmCTestResourceGroupsLexerHelper*` so lexer callbacks receive this helper directly.

## Control Flow
- The interface supports a staged parse: record scalar tokens, write one requirement into the current process template, then commit the template one or more times.

## Dependencies
- Depends on `cmCTestTestHandler` for the requirement struct type.
- The macro definition couples this header to the generated Flex interface.

## Integration Points
- Included by lexer/parser generated sources and by higher-level property parsing code that wants to translate a string into runtime resource-group structures.
- Output is consumed later by the multiprocess scheduler.

## Risks
- The class is intentionally parser-oriented, so its correctness is tied to external generated code calling methods in the right sequence.
- Because it stores output by reference, lifetime of the referenced container must outlive parsing.

## Test/Build Signals
- The header shows the parse contract clearly enough to support focused tests around repeated processes and requirement emission.
