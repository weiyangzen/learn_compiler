# Research: sources/autoconf/lib/autoconf/status.m4

## Purpose
This file is the `config.status` generation engine for Autoconf. It records requested outputs such as configured files, headers, links, commands, and subdirectories, then emits the shell script that materializes those outputs after `configure` has collected substitutions and feature results.

## Important APIs/data structures
- Registration helpers `_AC_CONFIG_COMMANDS_INIT`, `AC_FILE_DEPENDENCY_TRACE`, `_AC_CONFIG_DEPENDENCY`, `_AC_CONFIG_UNIQUE`, `_AC_CONFIG_FOOS`, `_AC_CONFIG_REGISTER`, and `_AC_CONFIG_REGISTER_DEST` collect output requests and enforce uniqueness.
- Public registration macros include `AC_CONFIG_FILES`, `AC_CONFIG_HEADERS`, `AC_CONFIG_LINKS`, `AC_CONFIG_COMMANDS`, `AC_CONFIG_COMMANDS_PRE`, `AC_CONFIG_COMMANDS_POST`, and `AC_CONFIG_SUBDIRS`.
- Obsolete compatibility interfaces `AC_LINK_FILES`, `AC_OUTPUT_COMMANDS`, and argumented `AC_OUTPUT` are translated into the newer registration model.
- `_AC_OUTPUT_FILES_PREPARE`, `_AC_OUTPUT_FILE`, `_AC_OUTPUT_HEADERS_PREPARE`, `_AC_OUTPUT_HEADER`, `_AC_OUTPUT_LINK`, `_AC_OUTPUT_COMMAND`, and `_AC_OUTPUT_MAIN_LOOP` are the main code-generation blocks emitted into `config.status`.
- `AC_OUTPUT` and `_AC_OUTPUT_CONFIG_STATUS` are the top-level finishers that write the actual `config.status` script.

## Control flow
During M4 expansion, registration macros append tags, dependencies, init commands, and post-actions into internal lists keyed by mode. They also validate duplicates, compute default `.in` dependencies, and remember metadata such as the first configured header and the full subdirectory set.

When `AC_OUTPUT` runs, it finalizes configure-time substitutions, prepares argument handling, writes the `config.status` script, and arranges for subdirectory recursion. The emitted script parses command-line targets, chooses default output sets when none are given, creates a temporary directory, and then loops over the registered tags in `_AC_OUTPUT_MAIN_LOOP`.

Each output mode has its own generated implementation. Configured files use sed and awk machinery prepared by `_AC_OUTPUT_FILES_PREPARE`; configured headers transform `confdefs.h` into an awk program that instantiates `config.h` templates; links copy or symlink source artifacts; custom commands run tagged shell fragments; and subdirectories rerun subordinate `configure` scripts with reconstructed arguments.

## Dependencies
- Deeply coupled to the rest of Autoconf core for substitution variables, `AC_SUBST` tracking, messaging, temp-file handling, auxiliary-file lookups, and `confdefs.h` generation.
- Uses tool assumptions around `sed`, `awk`, shell here-doc handling, symlinks, and recursive configure invocation.
- Depends on registration done by many other modules before `AC_OUTPUT` is expanded.

## Integration points
- Central handoff between feature detection and generated build/config artifacts.
- Consumes variables and defines collected across the entire configure run and turns them into `Makefile`, `config.h`, symlinked assets, and custom post-processing steps.
- Integrates with recursive builds through `AC_CONFIG_SUBDIRS` and with tracing tools through `AC_FILE_DEPENDENCY_TRACE`.

## Risks
- This file is operationally critical and very stateful. Bugs in registration, quoting, or here-doc generation can corrupt the entire `config.status` script.
- It carries extensive compatibility logic for old shells, awk implementations, sed limits, datarootdir transitions, and obsolete macros, which makes refactoring error-prone.
- The file mixes configure-time and config.status-time behavior; mistakes in when variables are expanded can produce subtle mis-substitutions or unsafe shell code.

## Test/build signals
- Successful operation produces a runnable `config.status` that can create requested files, headers, links, and custom outputs without quoting errors.
- Positive signals include correct `AC_SUBST` expansion, unchanged-file notices when header regeneration is unnecessary, and successful recursive configure invocations.
- Failures appear as explicit `AC_MSG_ERROR` cases for missing input files, inability to create `config.status`, broken output machinery, invalid tags, or failed sub-configures.
