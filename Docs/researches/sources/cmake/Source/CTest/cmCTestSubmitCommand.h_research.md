# Research: sources/cmake/Source/CTest/cmCTestSubmitCommand.h

## Purpose
This header declares the `ctest_submit` command adapter and the argument structure used to bridge script parsing into the submit handler.

## Important APIs/Data Structures
- `cmCTestSubmitCommand` inherits `cmCTestHandlerCommand`.
- Nested `SubmitArguments : HandlerArguments` stores flags and values for CDash upload mode, internal-test mode, build-id variable, upload file/type, retry settings, submit URL, explicit files, HTTP headers, and explicit parts.
- Private overrides are `GetName`, `CheckArguments`, `InitializeHandler`, `ProcessAdditionalValues`, and `InitialPass`.

## Control Flow
- The interface fits the generic handler-command pipeline: parse arguments, validate them, create the concrete handler, then post-process script-visible outputs.

## Dependencies
- Depends on `cmCTestHandlerCommand`, argument-parser helper types, and `cm::optional`.

## Integration Points
- The command hands fully-populated `SubmitArguments` into the shared handler-command infrastructure.
- `cmCTestSubmitHandler` is declared as a friend in the companion header so the command can configure private handler fields.

## Risks
- The argument structure is already broad, which suggests the submit command is carrying several legacy and modern modes in one surface.
- Optional `FILES` and `PARTS` combinations are semantically significant, so their representation must remain stable.

## Test/Build Signals
- The presence of explicit argument members for retrying, headers, files, and CDash upload highlights the main user-visible branches that should stay covered by script tests.
