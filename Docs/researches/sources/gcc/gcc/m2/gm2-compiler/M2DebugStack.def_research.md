# Research: sources/gcc/gcc/m2/gm2-compiler/M2DebugStack.def

## Purpose
This module formats and displays a compiler stack view with caller-provided accessors and annotations.

## Important APIs/Data Structures
It exports two callback types, `ProcedureWord = PROCEDURE (CARDINAL) : WORD` and `ProcedureString = PROCEDURE (CARDINAL) : String`, plus a single procedure `DebugStack`. `DebugStack` takes the stack depth and six accessor callbacks for numeric fields plus one annotation callback.

## Control Flow
The caller supplies the number of entries to inspect and a set of getters that know how to read the underlying stack representation. `DebugStack` then drives iteration and presentation, decoupling formatting from the stack's concrete storage.

## Dependencies
It depends on `SYSTEM.WORD` for numeric values and `DynamicStrings.String` for textual annotations.

## Integration Points
This module is a debugging helper for stack-based compiler subsystems, likely expression or parameter stacks. Because the stack layout is abstracted behind callbacks, it can be reused across different internal stack representations.

## Risks
The API assumes all callbacks agree on indexing and stack depth. If one accessor uses a different convention, the displayed stack can be misleading even though the compiler itself is correct.

## Test/Build Signals
Good signals are readable, aligned output for known stack contents and correct use of the annotation callback. Build problems would usually be callback signature mismatches rather than logic errors in this interface layer.
