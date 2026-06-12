# Research: sources/cmake/Source/cmDebuggerVariablesHelper.cxx

## Purpose
Builds debugger variable trees for many CMake runtime objects, including policy maps, list entries, file sets, tests, targets, makefiles, global generators, and whole stack frames. It is the translation layer from rich internal objects to `cmDebuggerVariables` nodes.

## Important APIs/Data Structures
The file implements many `Create` and `CreateIfAny` overloads on `cmDebuggerVariablesHelper`. The most consequential ones build trees for `cmDebuggerStackFrame`, `cmTarget`, `cmTest`, `cmMakefile`, `cmGlobalGenerator`, and collection-like inputs such as `cmBTStringRange`, `std::vector<std::string>`, and file-set lists.

## Control Flow
Each helper checks whether input data exists, then either returns `nullptr` or constructs a variable node whose callback snapshots selected properties into `cmDebuggerVariableEntry` vectors. Rich objects are represented recursively by attaching sub-variable collections such as target properties, include directories, cache variables, tests, file sets, and local variables derived from `cmStateSnapshot::ClosureKeys()`.

## Dependencies
Depends on a wide slice of CMake internals: `cmDebuggerStackFrame`, `cmDebuggerVariables`, `cmFileSet`, `cmGlobalGenerator`, `cmMakefile`, `cmState`, `cmTarget`, `cmTest`, listfile backtrace ranges, codecvt encoding enums, and numerous property/query helpers.

## Integration Points
`cmDebuggerThread::GetScopesResponse` uses the stack-frame helper to expose the current execution context to the debugger client. The other overloads are building blocks that recursively encode major CMake runtime objects into browsable DAP variable trees.

## Risks
This file is highly coupled to the evolving CMake object model, so adding or renaming target/test/makefile properties can silently age the debugger view. The heavy use of capturing lambdas also means care is required to avoid dangling references or overly expensive snapshot generation.

## Test/Build Signals
The breadth of supported object types makes debugger-variable integration tests valuable, especially for frame locals, cache variables, and target/test trees. Compile failures are also likely when internal object APIs change because this helper reaches into many subsystems directly.
