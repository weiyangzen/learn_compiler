# Research: sources/cmake/Source/cmFLTKWrapUICommand.cxx

## Purpose
Implements the `FLTK_WRAP_UI` CMake command, generating `.cxx` and `.h` sources from FLTK `.fl` UI files using the `fluid` executable.

## Important APIs/Data Structures
- `cmFLTKWrapUICommand` is the command entry point.
- Local `FinalAction` warns if the named target never existed.
- Uses `cmCustomCommand`, `cmCustomCommandLines`, and `cmSourceFile` objects to register generated outputs.
- Writes a `<target>_FLTK_UI_SRCS` definition containing generated source paths.

## Control Flow
The command validates its argument count, fetches `FLTK_FLUID_EXECUTABLE`, and uses the first argument as the target name. For each remaining UI file, it skips sources marked `WRAP_EXCLUDE`, computes output `.cxx`/`.h` paths in the current binary directory, and registers two custom commands that both invoke `fluid -c` with explicit `-h` and `-o` destinations. The generated `.cxx` source is then marked as depending on the generated header and original `.fl` file. After all files are processed, the command publishes the generated source list in `<target>_FLTK_UI_SRCS` and installs a deferred generator action that checks whether the target actually exists.

## Dependencies
- `cmMakefile`, `cmExecutionStatus`, `cmLocalGenerator`, and `cmListFileBacktrace`.
- `cmCustomCommand` machinery for generated-source registration.
- `cmSystemTools` and `cmSourceFile`.

## Integration Points
This is a command-layer integration point rather than a generator class. It plugs into the makefile command parser, affects include directories and target source lists indirectly through a variable, and adds generation-time validation via `AddGeneratorAction`.

## Risks
- The command emits generated-source variables but does not directly attach the sources to the target, preserving historical behavior but requiring the caller to consume the variable correctly.
- Header and source outputs are modeled as two separate custom commands cloned from the same base command, which can create subtle dependency/duplication concerns.
- The final target-existence diagnostic is only an author warning, so configuration can proceed with a silently ineffective wrap step if the variable is unused.

## Test/Build Signals
Good coverage would include correct variable population, honoring `WRAP_EXCLUDE`, generation of paired `.cxx`/`.h` outputs, include-directory injection, and the deferred warning path when the named target is missing.
