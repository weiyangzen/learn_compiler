# Research: sources/cmake/Source/cmInstrumentationCommand.cxx

## Purpose
Implements the `cmake_instrumentation()` command parser that validates requested API/data versions, maps option and hook strings to enums, accepts callback command vectors, and records custom content/query files in the active `cmInstrumentation` instance.

## Important APIs/Data Structures
- `validateVersion(...)` accepts only integer version `1`.
- `EnumParser(...)` is a generic string-to-enum helper over the `OptionString` and `HookString` tables.
- `cmInstrumentationCommand(args, status)` parses `API_VERSION`, `DATA_VERSION`, `OPTIONS`, `HOOKS`, `CALLBACK`, and `CUSTOM_CONTENT`.
- `CUSTOM_CONTENT` supports `STRING`, `BOOL`, `LIST`, and raw `JSON` payload types.

## Control Flow
The command rejects empty invocation and use from an initial cache. It then parses structured arguments with `cmArgumentParser`, validates versions, converts options and hooks to sets, converts each custom-content tuple into a `Json::Value`, appends that to the instrumentation object, and finally asks the instrumentation service to write a generated query file.

## Dependencies
Depends on `cmArgumentParser`, `cmExecutionStatus`, `cmInstrumentation`, `cmInstrumentationQuery`, `cmList`, JsonCpp, and `cmMakefile`.

## Integration Points
This is the author-facing entry point for creating generated instrumentation queries during configure. It reaches the singleton-like instrumentation service through `status.GetMakefile().GetCMakeInstance()->GetInstrumentation()`.

## Risks
Unsupported versions hard-fail, which is good for schema safety but brittle for clients. `CUSTOM_CONTENT` is positional and type-string based, so malformed tuples fail at runtime. JSON parsing errors are surfaced directly from the provided string.

## Test/Build Signals
Tests should cover bad version strings, unknown hooks/options, initial-cache rejection, each `CUSTOM_CONTENT` type, and generated query emission.
