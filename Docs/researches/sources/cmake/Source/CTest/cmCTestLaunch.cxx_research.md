# Research: sources/cmake/Source/CTest/cmCTestLaunch.cxx

## Purpose
Implements `ctest --launch`, the wrapper used around build tool commands so CTest can capture compiler/linker output, detect warnings/errors, and emit XML failure fragments.

## Important APIs/Data Structures
Key methods are `ParseArguments()`, `HandleRealArg()`, `RunChild()`, `Run()`, `CheckResults()`, `LoadScrapeRules()`, `ScrapeLog()`, `Main()`, and `LoadConfig()`. `cmCTestLaunchReporter` owns most persistent reporting state, while this file handles process execution and high-level decision making.

## Control Flow
The constructor parses launcher metadata up to `--`, records the real command, seeds reporter filenames, and chooses between passthrough and logging mode. `Run()` instruments the command, executes `RunChild()`, then in normal mode either exits quietly on success or, if there is a nonzero exit code or a scraped warning, loads launch config and asks the reporter to write XML. `RunChild()` builds a `cmUVProcessChain`, optionally captures stdout/stderr into temp files while echoing them to the console, and records exit status and spawn exceptions.

## Dependencies
Depends on `cmUVProcessChain`/`cmUVStream`/libuv for asynchronous process IO, `cmInstrumentation` for command instrumentation hooks, `cmCTestLaunchReporter` for XML generation, `cmake`/`cmMakefile`/`cmGlobalGenerator` for reading `CTestLaunchConfig.cmake`, and regex/file helpers from `cmsys` and `cmSystemTools`.

## Integration Points
This code is wired into the `ctest` executable’s `--launch` mode and expects build-system-generated flags such as `--source`, `--target-name`, `--object-dir`, and `--filter-prefix`. It consumes environment variable `CTEST_LAUNCH_LOGS` indirectly through the reporter and reads custom warning suppression files from the configured log directory.

## Risks
Correct behavior depends heavily on externally generated launcher arguments and filesystem layout. Warning scraping is regex-based and can produce false positives or false negatives, and response-file expansion is Windows-specific and only implemented for one argument shape.

## Test/Build Signals
Primary signals are child exit status, captured `launch-*-out.txt` / `launch-*-err.txt` files, warning/error XML fragments, and visible stderr output when the separator or command spawn fails. Build correctness depends on libuv process support and command instrumentation integration.
