# Research: sources/cmake/Source/CTest/cmCTestHandlerCommand.h

## Purpose
Defines the reusable template-like base class for CTest commands that wrap a `cmCTestGenericHandler`.

## Important APIs/Data Structures
Important structs are `BasicArguments` and `HandlerArguments`, which add common keywords like `CAPTURE_CMAKE_ERROR`, `APPEND`, `QUIET`, `RETURN_VALUE`, `SOURCE`, `BUILD`, and `SUBMIT_INDEX`. The header provides parser builders `MakeBasicParser()` and `MakeHandlerParser()`, the templated `Invoke(...)` helper, and virtual customization points `GetName()`, `CheckArguments()`, `InitializeHandler()`, and `ProcessAdditionalValues()`.

## Control Flow
Derived commands typically define their own argument struct, extend the parser with extra keywords, then call `Invoke(...)`. That funnels execution into `InvokeImpl(...)` and ultimately `ExecuteHandlerCommand(...)`, while still allowing derived classes to customize handler creation and post-processing.

## Dependencies
The header depends on `cmArgumentParser`, `cmCTestCommand`, string-view helpers, and STL functional/memory/type-traits facilities.

## Integration Points
This class is the foundation for command objects like `cmCTestMemCheckCommand`. It bridges argument parsing in the CMake command layer to the runtime handler hierarchy in `Source/CTest`.

## Risks
The design relies on inheritance plus templates plus runtime virtual dispatch, which is flexible but easy to misuse if a derived command binds the wrong argument type or forgets to override `GetName()`. Duplicate keyword detection also depends on parser bookkeeping rather than stronger compile-time structure.

## Test/Build Signals
Compile-time signals include template and inheritance correctness. Runtime command tests are needed to verify parser bindings, unknown-argument rejection, and handler instantiation behavior.
