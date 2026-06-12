# Research: sources/cmake/Source/cmcldeps.cxx

## Purpose

`cmcldeps.cxx` implements a Windows-only helper executable used with Ninja/MSVC-style toolchains. It wraps compiler/resource-tool invocations, enables `/showIncludes`, captures emitted include lines, and writes GCC-style `.d` dependency files so Ninja can track header dependencies from `cl.exe` and related resource-compilation flows.

## Important APIs/data structures

- Fatal/usage path:
  - `Fatal`
  - `usage`
- Command-line parsing helpers:
  - `_setargv()` disables wildcard expansion
  - `trimLeadingSpace`
  - `replaceAll`
  - `getArg`
  - `parseCommandLine`
- Dependency-file generation:
  - `escapePath`
  - `outputDepFile`
- Tool execution:
  - `process`
- Main data passed across the program:
  - parsed strings for `lang`, `srcfile`, `dfile`, `objfile`, `prefix`, `clpath`, `binpath`, and trailing tool command text
  - a `std::vector<std::string>` of include paths accumulated from `/showIncludes` output.

## Control flow

The executable uses `GetCommandLineW()` instead of normal `argc/argv` parsing so it can preserve the trailing tool command verbatim and avoid re-escaping complexity.

- `main` calls `parseCommandLine` to split the wrapper’s fixed positional arguments from the remaining command text.
- It derives a short source filename to suppress the compiler’s first echoed line from normal output handling.
- For `lang == "RC"`:
  - it sanitizes `/nologo` duplication
  - rewrites the resource-compiler output argument so a preprocessing-only `cl.exe` invocation can be used to emit `/showIncludes`
  - builds a `cl.exe` command with `/P /DRC_INVOKED /nologo /showIncludes /TC`
  - runs `process(...)` in the object directory to capture dependencies and write the `.d` file without producing the final object
  - if that succeeds, invokes the real resource compiler/tool through a second `process(...)` call without dependency-file output.
- Any other language currently falls through to `usage("Invalid language specified.")` and exits with failure in the inspected code slice.

Inside `process`:

- the command string is tokenized with `cmSystemTools::ParseWindowsCommandLine`
- `cmSystemTools::RunSingleCommand` executes the tool and captures combined output
- output is scanned line by line
  - lines prefixed with the configured `/showIncludes` prefix are collected as include dependencies
  - non-include lines are forwarded to stdout unless suppressed by the “first source filename line” special case or `quiet` mode on successful execution
- on successful execution, `outputDepFile` writes a Make-style dependency file whose target is the object path and whose prerequisites are canonicalized, deduplicated, build-directory-relative include paths.

## Dependencies

- Windows APIs: `windows.h`, `ExitProcess`, `GetCommandLineW`
- encoding and filesystem support from `cmsys`
- CMake utility helpers:
  - `cmStringAlgorithms`
  - `cmSystemTools`
  - `cmsys::SystemTools`
- standard algorithms and stream classes for path normalization and line parsing.

## Integration points

- This tool is designed to be called by generated Ninja/MSVC build rules rather than by end users directly.
- It depends on a caller supplying the localized `/showIncludes` prefix, output paths, compiler path, and actual tool command tail.
- The emitted `.d` format is aligned with Ninja/GCC-style dependency consumption.
- The RC path explicitly composes `cl.exe` preprocessing with the actual resource compiler, so it bridges two different Windows tool behaviors into one dependency-tracking contract.

## Risks

- The parser is positional and custom; malformed quoting or missing arguments abort the process with fatal usage output.
- Only the RC branch is visible in the inspected implementation path, so support for `C`/`CXX` either lives elsewhere or is absent here; if absent, callers relying on those modes would fail immediately.
- Dependency normalization is Windows-path-specific and assumes backslash canonicalization plus build-directory relativization; mismatches with generated Ninja paths would break incremental builds.
- `process` captures stdout/stderr into one string and reparses it, so tool-output format changes or localized `/showIncludes` prefixes can silently break dependency extraction.
- Failure to open the `.d` file is not fatal in `outputDepFile`, which can hide dependency tracking problems behind apparently successful compilations.

## Test/build signals

- The file’s own banner and usage text explicitly describe its role as a `/showIncludes` wrapper generating `.d` files compatible with GCC/Ninja expectations.
- Good integration-test signals are:
  - RC compilation producing a `.d` file with deduplicated, escaped paths
  - preservation of ordinary compiler/resource diagnostics on stdout
  - proper handling of `/nologo`
  - behavior when dependency-file output cannot be opened
  - failure behavior for malformed command lines or unsupported language values.
