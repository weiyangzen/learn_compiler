# Research: sources/cmake/Source/CTest/cmCTestTestCommand.h

## Purpose
This header declares the `ctest_test` command adapter and the full argument structure for configuring a test-stage run from CTest scripts.

## Important APIs/Data Structures
- `cmCTestTestCommand` inherits `cmCTestHandlerCommand`.
- Nested `TestArguments : HandlerArguments` stores test-range filters, include/exclude regexes, label filters, fixture filters, optional parallel level, repeat mode, random scheduling flags, stop time, test load, resource spec file, JUnit output, coverage tool, stop-on-failure, and preset metadata.
- Template `MakeTestParser` binds script keywords to those fields and reuses the generic handler parser.
- Private overrides are `GetName`, `InitializeActualHandler`, `InitializeHandler`, and `InitialPass`.

## Control Flow
- The declared parser contract shows that scripts first populate `TestArguments`, then the command creates/configures a handler based on those values.
- `InitializeActualHandler` exists as an overridable factory seam before common option application.

## Dependencies
- Depends on `cmArgumentParser`, parser helper types, `cmCTestHandlerCommand`, and `cm::optional`.
- Forward-declares `cmCTestTestHandler` because the concrete factory is implemented in the `.cxx`.

## Integration Points
- This command is the argument-level bridge into `cmCTestTestHandler` and, transitively, `cmCTestMultiProcessHandler`.
- The presence of preset-related fields indicates direct integration with `CMakePresets.json` execution settings.

## Risks
- The argument surface is large and contains several overlapping ways to express selection and scheduling, so parser stability is important.
- Optional `PARALLEL_LEVEL` uses `ArgumentParser::Maybe`, meaning the distinction between omitted and explicitly empty is semantically significant.

## Test/Build Signals
- The binding table itself is a contract surface for script parsing tests.
- Since `MakeTestParser` is templated for subclasses, downstream specializations can reuse the same keyword grammar while substituting handler types.
