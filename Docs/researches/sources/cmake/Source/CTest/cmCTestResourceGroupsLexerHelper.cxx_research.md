# Research: sources/cmake/Source/CTest/cmCTestResourceGroupsLexerHelper.cxx

## Purpose
This helper is the semantic-action companion for the resource-groups lexer/parser. It accumulates parsed process/resource requirements into the `cmCTestTestHandler` structure used later by the scheduler.

## Important APIs/Data Structures
- Constructor stores a reference to the output vector of per-process requirement lists.
- `ParseString` drives the generated lexer using `cmCTestResourceGroups_yylex_*` APIs.
- Mutable parse state consists of `ProcessCount`, `ResourceType`, `NeededSlots`, and the current `Process` requirement list.
- `WriteRequirement` appends one `cmCTestTestResourceRequirement`.
- `WriteProcess` replicates the current requirement set `ProcessCount` times into the final output and then resets transient state.

## Control Flow
- `ParseString` initializes a reentrant lexer with `this` as `YY_EXTRA_TYPE`, scans the input string, runs the lexer, destroys the buffer, and returns success only when the lexer returns `0`.
- Lexer actions call setter methods to stage parsed tokens, then call `WriteRequirement` or `WriteProcess` to commit them.

## Dependencies
- Depends on generated lexer symbols from `cmCTestResourceGroupsLexer.h`.
- Uses `cmCTestTestHandler::cmCTestTestResourceRequirement` as the output schema.

## Integration Points
- This helper sits between textual `RESOURCE_GROUPS` property parsing and the runtime resource allocator in `cmCTestMultiProcessHandler`.
- The `YY_EXTRA_TYPE` macro is the bridge that lets generated lexer code call back into this C++ object.

## Risks
- Parsing correctness depends on generated lexer actions setting `ProcessCount`, `ResourceType`, and `NeededSlots` in the right order.
- `NeededSlots` has no local default initialization in the constructor path shown here, so correctness depends on grammar actions always assigning it before `WriteRequirement`.

## Test/Build Signals
- `ParseString` provides a clean boolean success/failure surface for parser tests.
- Replication behavior in `WriteProcess` is an especially important observable detail because one textual group can expand into multiple identical per-process entries.
