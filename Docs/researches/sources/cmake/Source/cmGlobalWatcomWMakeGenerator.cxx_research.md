# Research: sources/cmake/Source/cmGlobalWatcomWMakeGenerator.cxx

## Purpose
Implements the Watcom WMake global generator specialization on top of the Unix makefile generator. The file mostly configures generator defaults, compiler command names, command-line advice, and the fact that WMake does not support parallel build levels.

## Important APIs/Data Structures
- The constructor configures generator traits: `FindMakeProgramFile = "CMakeFindWMake.cmake"`, optional Windows-shell state, colored tool output, symbolic-rule behavior, `@%null` empty-rule hack, `!include`, line continuation as `"&\n"`, Windows `NULL` definition, and `-h` as the silent flag.
- `EnableLanguage(...)` publishes Watcom-specific definitions including `WATCOM`, `CMAKE_QUOTE_INCLUDE_PATHS`, `CMAKE_MANGLE_OBJECT_FILE_NAMES`, `CMAKE_MAKE_SYMBOLIC_RULE`, and default compiler names `wcl386`.
- `SetSystemName(...)` switches compiler defaults to `wcl` for `CMAKE_SYSTEM_PROCESSOR == I86`.
- `GetDocumentation()` returns the human-facing generator description.
- `GenerateBuildCommand(...)` delegates to the Unix makefile generator while forcing `NO_BUILD_PARALLEL_LEVEL`.
- `GetShortBinaryOutputDir()` returns `_o`.
- `PrintBuildCommandAdvice(...)` warns when a parallel jobs value was requested, then delegates with parallelism disabled.

## Control Flow
Construction preconfigures the generator’s behavior before any project is processed. Language enablement then seeds Watcom-specific cache/definition values and delegates to the Unix makefile pipeline. Build-command generation and command-advice printing both deliberately erase any requested parallelism to match WMake capabilities.

## Dependencies
- Inherits from `cmGlobalUnixMakefileGenerator3`.
- Uses `cmMakefile`, `cmState`, and the global `cmake` instance for state mutations.
- Uses `cmSystemTools`-independent string/view helpers only minimally; most work is simple generator-state assignment.

## Integration Points
- `CMakeFindWMake.cmake` is the external make-program detection module tied to this generator.
- Generated definitions such as `CMAKE_GENERATOR_CC` and `CMAKE_GENERATOR_CXX` feed directly into Watcom compiler detection and makefile emission.
- The state flags `SetWindowsShell(true)` and `SetWatcomWMake(true)` inform other generator subsystems about shell semantics and backend type.

## Risks
- The implementation assumes a small set of processor/compiler-name mappings. Non-`I86` Watcom environments may need more nuanced compiler selection elsewhere.
- Parallel build requests are silently downgraded after a warning, so users may believe `-j` is honored unless they inspect output.
- The generator inherits from a Unix makefile backend but toggles Windows behaviors conditionally, which can produce platform-specific edge cases.

## Test/Build Signals
- Configuration signal: enabling languages should define Watcom-specific generator variables and select `wcl386` or `wcl` depending on processor.
- Build signal: build command generation should never propagate a parallel build level.
- User-facing signal: requesting parallel jobs should print the explicit WMake warning from `PrintBuildCommandAdvice`.
- Output-layout signal: short binary output directories should use `_o`.
