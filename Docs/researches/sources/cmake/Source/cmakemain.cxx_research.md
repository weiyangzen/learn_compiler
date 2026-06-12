# Research: sources/cmake/Source/cmakemain.cxx

## Purpose

`cmakemain.cxx` is the executable frontend for the `cmake` binary. It parses the first layer of command-line mode selection, prints top-level help/documentation, installs message and progress callbacks, and dispatches to either the generic `cmake` object or specialized handlers for `--build`, `--install`, `--workflow`, `--open`, and `-E`.

## Important APIs/data structures

- Frontend helpers:
  - `do_command`: forwards `cmake -E` requests to `cmcmd::ExecuteCMakeCommand`
  - `do_cmake`: handles the default configure/help/script/find-package path
  - `do_build`, `do_install`, `do_workflow`, `do_open`: parse subcommand-specific arguments and call into `cmake`
- Message/progress plumbing:
  - `cmakemainGetMakefile`
  - `cmakemainGetStack`
  - `cmakemainMessageCallback`
  - `cmakemainProgressCallback`
- Parsing helpers:
  - `getShowCachedCallback`
  - `extract_job_number`
  - `extract_job_number_lambda_builder`
  - `parse_default_directory_permissions`
- Key local data structures:
  - `cmCommandLineArgument` vectors for each command family
  - `cmBuildArgs`, `cmBuildOptions`, and preset argument structs
  - temporary booleans tracking mode switches like wizard mode, cache listing, clean handling, and verbose behavior.

## Control flow

`main` performs the outermost dispatch:

- initializes console encoding and libuv resources
- resolves CMake resources
- checks `argv[1]` for subcommands in this order: `--build`, `--install`, `--open`, `--workflow`, `-E`, `--print-config-dir`
- falls back to `do_cmake` for normal configure/help/script/find-package behavior.

`do_cmake` is the primary general frontend:

- validates that the logical working directory exists
- in non-bootstrap builds, checks documentation options first and prints generated help text using a help-role `cmake` instance
- parses high-level role switches (`-P`, `--find-package`, `--list-presets`) and UI-style toggles (`-L`, `-LA`, `-LR`, `-N`, `--system-information`)
- constructs a `cmake` object for the resolved role
- installs callbacks so user-visible messages and progress output include current listfile stack context when debug output is enabled
- calls `cm.Run(parsedArgs, view_only)`
- optionally prints filtered cache entries after the run
- normalizes nonzero results so the process returns non-negative exit codes except when script mode requested an explicit exit code.

The specialized subcommand handlers are thin but important:

- `do_build` parses build presets, parallelism, targets, config, package-reference resolution, verbosity, and native passthrough options, then delegates to `cmake::Build`.
- `do_install` parses install config/component/prefix/permissions/parallelism/strip flags, builds a script-mode command vector when needed, and delegates installation through `cmInstallScriptHandler` and instrumentation.
- `do_workflow` parses workflow preset arguments and calls `cmake::Workflow`.
- `do_open` parses one directory argument and calls `cmake::Open`.

## Dependencies

- Core backend: `cmake.h`, `cmState`, `cmMakefile`, `cmGlobalGenerator`
- CLI parsing and docs: `cmCommandLineArgument`, `cmDocumentation`, `cmDocumentationEntry`
- build/install infrastructure: `cmBuildArgs`, `cmBuildOptions`, `cmInstallScriptHandler`
- instrumentation and preset support in non-bootstrap builds
- console/encoding/runtime support: `cmStdIo*`, `cmsys::Encoding`, `libuv`
- regex and string utilities for cache filtering and permission parsing.

## Integration points

- This file is the bridge from raw process arguments to `cmake` object methods.
- Message callback registration integrates the global `cmSystemTools` reporting channel with `cmake`’s current `cmMakefile` stack context.
- Cache-listing flags (`-L*`) rely on the backend run having already loaded the cache and state.
- `do_install` integrates with `cmInstallScriptHandler` and can spawn nested script-mode `cmake` executions for non-parallel install scripts.
- `main` delegates `-E` to `cmcmd`, so this file is also the switchboard between project-generation flows and CMake command-mode utilities.

## Risks

- Argument parsing is intentionally split between this frontend and `cmake::SetArgs`/`SetCacheArgs`; inconsistencies between layers can produce surprising behavior.
- `do_cmake` preserves “last relevant mode wins” semantics except for script-mode `--`, so mode precedence bugs here can change compatibility with existing CLI usage.
- Exit-code normalization is platform-motivated; changing it can break scripts that depend on current behavior, especially in script mode.
- `do_build` and `do_install` have custom parsers and environment fallbacks for parallelism; invalid-number handling or defaulting changes can affect automation.
- Callback behavior depends on debug output and current makefile availability, so diagnostics may vary by execution phase.

## Test/build signals

- Separate handlers for `--build`, `--install`, `--workflow`, `--open`, and default configure imply distinct CLI integration coverage.
- The documentation-print path is dynamic and depends on registered generators and standard option tables, making it a likely regression surface.
- Cache listing flags are post-run behaviors that need tests against real cache contents and regex filters.
- Parallelism parsing through `-j`, `--parallel`, `CMAKE_BUILD_PARALLEL_LEVEL`, and `CMAKE_INSTALL_PARALLEL_LEVEL` is a visible user contract.
- Bootstrap guards around build/install/workflow support indicate that some command families are intentionally unavailable in bootstrap binaries and should be validated as such.
