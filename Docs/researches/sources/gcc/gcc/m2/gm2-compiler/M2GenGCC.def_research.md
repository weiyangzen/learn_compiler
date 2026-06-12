# Research: sources/gcc/gcc/m2/gm2-compiler/M2GenGCC.def

## Purpose
This module is the direct frontend-to-GCC conversion layer that turns gm2 quadruples and selected semantic values into GCC trees.

## Important APIs/Data Structures
Its API centers on `ConvertQuadsToTree` and `ResolveConstantExpressions`. Supporting tree helpers include `GetHighFromUnbounded`, `StringToChar`, `LValueToGenericPtr`, `ZConstToTypedConst`, and `PrepareCopyString`. The module uses `WalkAction`, `location_t`, `tree`, and `BasicBlock`.

## Control Flow
One control path consumes a quad range and emits GCC tree structure. Another walks basic blocks to resolve constant expressions, invoking a callback whenever a symbol becomes solved. The helper procedures support specific conversion subproblems such as unbounded-array `HIGH`, string-to-char coercion, pointer coercion, typed zero constants, and string-copy preparation.

## Dependencies
It depends on `M2GCCDeclare.WalkAction`, GCC `location_t`/`tree`, and `M2BasicBlock.BasicBlock`.

## Integration Points
This is the primary handoff from frontend IR to GCC IR. It works closely with declaration logic, constant folding, and string/array semantics.

## Risks
Tree generation is sensitive to both GCC API expectations and frontend type rules. Helpers like `PrepareCopyString` expose tricky boundary conditions around nul termination, destination truncation, and exact string type construction.

## Test/Build Signals
Strong signals are successful conversion of representative quad ranges, constant folding that resolves symbols and triggers callbacks, and correct string/char conversion behavior. Build breakage is likely when GCC `tree` or location APIs evolve.
