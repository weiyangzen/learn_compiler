# Research: sources/cmake/Source/cmFunctionBlocker.h

## Purpose
Declares the abstract base class for deferred logical-block handling in the CMake language interpreter.

## Important APIs/Data Structures
- Public API: `IsFunctionBlocked`, `SetStartingContext`, and `GetStartingContext`.
- Pure virtual hooks define the block contract: start command name, end command name, argument matching, and replay behavior.
- Protected state is not exposed directly; private members `Functions`, `StartingContext`, and `ScopeDepth` implement the capture stack.

## Control Flow
- Subclasses are expected to be installed into `cmMakefile`, receive every parsed command until closure, then replay their buffered `Functions` once the matching end command arrives.
- `EndCommandSupportsArguments()` lets subclasses opt into stricter end-command validation.

## Dependencies
- Depends on `cmListFileCache` data types and forward declarations for `cmExecutionStatus` and `cmMakefile`.
- Uses `cm::string_view` for command-name matching.

## Integration Points
- Acts as the common abstraction behind `foreach`, `function`, and similar block constructs.
- Stores the originating source context so diagnostics and backtraces can report both opening and closing locations.

## Risks
- The abstraction assumes subclasses can safely replay buffered commands after removal from the blocker stack; misuse could create recursion or stale-context bugs.
- Because the base owns command buffering, any future block type with unusual streaming semantics may not fit cleanly.

## Test/Build Signals
- Build signals are straightforward interface compatibility with subclasses.
- Integration tests should verify that subclasses set starting context and implement matching rules consistently.
