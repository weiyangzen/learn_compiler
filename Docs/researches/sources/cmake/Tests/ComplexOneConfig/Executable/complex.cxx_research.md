# Research: sources/cmake/Tests/ComplexOneConfig/Executable/complex.cxx

## Purpose
This file belongs to the one-config Complex executable fixture covering generated headers, compile flags, build events, and EXCLUDE_FROM_ALL behavior and acts as an executable-side probe that returns success only when the expected build or runtime condition holds.

## Important APIs/data structures
- Preprocessor macro `S_ISDIR`.
- Function `cmFailed()` is defined here.
- Function `cmPassed()` is defined here.
- Function `TestAndRemoveFile()` is defined here.
- Function `TestDir()` is defined here.
- Function `ForceStringUse()` is defined here.
- Function `main()` is defined here.
- Header dependency `cmTestConfigure.h` shapes the available ABI or constants.
- Header dependency `cmTestConfigureEscape.h` shapes the available ABI or constants.
- Header dependency `cmTestGeneratedHeader.h` shapes the available ABI or constants.
- Header dependency `cmVersion.h` shapes the available ABI or constants.

## Control flow
- `main()` executes a straight-line validation path through `S_ISDIR()`, `TestLinkGetType()`, `stat()`, `remove()`, `push_back()`, `x()` before returning a pass/fail status.

## Dependencies
- Includes `cmTestConfigure.h`.
- Includes `cmTestConfigureEscape.h`.
- Includes `cmTestGeneratedHeader.h`.
- Includes `cmVersion.h`.
- Includes `Aout.h`.
- Includes `ExtraSources/file1.h`.
- Expects externally provided symbol `TestCFlags()`.
- Expects externally provided symbol `TestTargetCompileFlags()`.
- Expects externally provided symbol `NameConflictTest1()`.
- Expects externally provided symbol `NameConflictTest2()`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/ComplexOneConfig/Executable/CMakeLists.txt`.
- Shares its directory with `A.cxx`, `A.h`, `A.hh`, `A.txt`, `CMakeLists.txt`, which together define the fixture behavior.

## Risks
- The file carries platform-specific import/export or Windows API paths that can diverge across toolchains.

## Test/build signals
- Uses process exit codes as the primary pass/fail signal for the enclosing CTest case or build step.
