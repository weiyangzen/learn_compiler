# Research: sources/cmake/Source/cmGlobalNMakeMakefileGenerator.h

## Purpose
`cmGlobalNMakeMakefileGenerator.h` declares the NMake makefile generator, a Windows-oriented subclass of `cmGlobalUnixMakefileGenerator3` that adds NMake-specific encoding, build-command, build-tool-discovery, and diagnostic behavior.

## Important APIs/Data Structures
- Public generator surface includes `GetName`, `GetActualName`, `GetDocumentation`, `EnableLanguage`, `IsGNUMakeJobServerAware`, and `GetMakefileEncoding`.
- Protected overrides `GenerateBuildCommand` and `PrintBuildCommandAdvice` customize `cmake --build` behavior for NMake.
- Private members `NMakeSupportsUTF8` and `NMakeVersion` store feature-probe results.
- Private helper methods `FindMakeProgram`, `CheckNMakeFeatures`, and `PrintCompilerAdvice` drive build-tool probing and environment diagnostics.

## Control Flow
- The header shows that this generator participates in the standard makefile generator pipeline but intercepts both configuration-time tool discovery and build-time command emission.
- Encoding selection is data-driven: `GetMakefileEncoding` consults `NMakeSupportsUTF8`, which must be set by the feature probe implemented in the `.cxx`.
- `IsGNUMakeJobServerAware` being false and `PrintBuildCommandAdvice` being overridden together signal that parallel-build handling is explicitly constrained.

## Dependencies
- Inherits from `cmGlobalUnixMakefileGenerator3`.
- Depends on `cm_codecvt_Encoding.hxx` for the encoding enum returned to the rest of the generation pipeline.
- Uses `cmValue` in the private compiler-advice hook and the common factory abstraction for registration.

## Integration Points
- Factory registration exposes the generator as `NMake Makefiles`.
- The build-tool probe and encoding result integrate with the generic makefile writer, affecting how output files are encoded on disk.
- The build-command override plugs into `cmake --build` while the language-enablement override ties the generator to Visual C++ defaults.

## Risks
- The class contract spans both file-encoding policy and runtime build invocation, so probing failures can affect generated files as well as command execution.
- Private state around `NMakeVersion` and `NMakeSupportsUTF8` must stay synchronized with `FindMakeProgram`; if discovery is bypassed or cached incorrectly, encoding decisions may be wrong.
- The NMake-specific specialization is subtle because it inherits from a Unix makefile generator base; maintainers need to keep Windows/NMake assumptions explicit.

## Test/Build Signals
- Generator help/selection should expose the canonical `NMake Makefiles` name.
- Tests should verify that makefile encoding changes with probed NMake version and that parallel-build requests are reported as unsupported.
- The declared overrides identify the main observable specialization points: compiler defaults, make-program probing, build-command generation, and warning/advice messaging.
