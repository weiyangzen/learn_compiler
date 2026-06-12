# Research: sources/cmake/Source/cmInstallScriptHandler.h

## Purpose
Declares the runtime helper that executes generated install scripts and tracks the commands needed for serial or parallel installation.

## Important APIs/Data Structures
- `cmInstallScriptHandler(std::string, std::vector<std::string>, std::string, std::vector<std::string>&)` constructs the runnable script list.
- `IsParallel()`, `Install(...)`, and `GetScripts()` expose execution behavior.
- `InstallScript` carries the path, config, and command line for one script.
- Nested `InstallScriptRunner` owns command execution and output capture for one script process.

## Control Flow
The public API is two-phase: build the script set in the constructor, then execute it through `Install`. `InstallScriptRunner` is deliberately separated so the handler can queue many runners against the same event loop.

## Dependencies
The header depends on `cmUVProcessChain.h`, `cmUVStream.h`, and forward-declares `cm::uv_loop_ptr` and `cmInstrumentation`.

## Integration Points
It bridges generated install metadata with the actual process-execution layer. The exposed `GetScripts()` method also makes it possible for higher-level code to inspect the planned work before running it.

## Risks
The command vectors are mutable and assembled incrementally, so constructor correctness is critical. Output and process-chain ownership are entirely internal; callers only get aggregate success/failure.

## Test/Build Signals
The presence of explicit parallel and runner abstractions indicates expected coverage around concurrency, instrumentation wrapping, and output reporting.
