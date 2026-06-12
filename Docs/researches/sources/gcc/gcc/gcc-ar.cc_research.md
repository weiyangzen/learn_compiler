# Research: sources/gcc/gcc/gcc-ar.cc

## Purpose
`gcc-ar.cc` is a wrapper executable for `ar`, `ranlib`, or `nm` that injects GCC’s LTO plugin when available and locates the correct target-specific binutils binary relative to the installed GCC layout.

## Important APIs/data structures
- Prefix state is kept in `path_prefix` objects `target_path` and `path`, filled by `prefix_from_string`, `prefix_from_env`, and `add_prefix_begin`.
- Installation/relocation constants such as `STANDARD_EXEC_PREFIX`, `STANDARD_LIBEXEC_PREFIX`, `STANDARD_BINDIR_PREFIX`, `TOOLDIR_BASE_PREFIX`, `DEFAULT_TARGET_MACHINE`, and `DEFAULT_TARGET_VERSION` define how tool lookup is derived.
- `setup_prefixes` computes relocated `self_exec_prefix`, `self_libexec_prefix`, and `self_tooldir_prefix` using `make_relative_prefix` and `concat`.
- Process execution relies on `pex_one`, response-file helpers `expandargv` and `writeargv`, temporary-file creation via `make_temp_file`, and executable lookup via `find_a_file`.

## Control flow
- `main` starts by calling `setup_prefixes(av[0])`, which initializes search paths based on either `GCC_EXEC_PREFIX` or the program path.
- It scans arguments for `-B` prefixes, removes the consumed option(s) from `argv`, normalizes directory separators, and prepends the prefix to both general and target-specific search paths.
- When `HAVE_LTO_PLUGIN > 0`, it locates `LTOPLUGINSONAME` in the target path and exits with an error if the plugin cannot be found.
- It then locates the wrapped tool named by `PERSONALITY`; under cross-directory layouts it also tries `<target>-<personality>` on the generic path.
- `expandargv` resolves any `@file` arguments. If expansion occurs, the wrapper later emits a temporary response file and replaces the argument vector with `@tempfile`.
- For `gcc-ar`, the code prepends `-` to the first operation argument when needed so plain operation bundles are accepted.
- A new argv is built with optional `--plugin <plugin>`, then executed via `pex_one`. Exit status is translated back to GCC-style success/failure, signal termination is reported, and temporary response files are removed.

## Dependencies
- GCC configuration headers `config.h` and `system.h`.
- libiberty helpers from `libiberty.h` and file lookup from `file-find.h`.
- Platform process and status macros such as `WIFSIGNALED`, `WTERMSIG`, and `WIFEXITED`.

## Integration points
- This file is compiled into personality-specific wrappers by defining `PERSONALITY` at build time.
- It integrates GCC with binutils and LTO by ensuring archive/indexing tools see the GCC LTO plugin automatically.
- Search path behavior mirrors GCC driver relocation logic, so installation layout changes affect this wrapper and the main driver consistently.

## Risks
- Prefix relocation is installation-sensitive; incorrect `STANDARD_*` or `TOOLDIR_BASE_PREFIX` values will make tool discovery fail at runtime.
- Argument rewriting is manual rather than `getopt`-based, so edge cases around `-B`, `@file`, and personality-specific argument conventions are easy regression points.
- If plugin injection is enabled but plugin discovery fails, the wrapper hard-fails before invoking the underlying binutils tool.

## Test/build signals
- Build-time macros `PERSONALITY`, `HAVE_LTO_PLUGIN`, and `CROSS_DIRECTORY_STRUCTURE` materially change behavior.
- User-visible failure messages around plugin lookup, binary lookup, temporary file handling, and process execution are the main runtime diagnostics.
- Successful integration is signaled by wrapped tool execution with `--plugin` present when LTO support is built in.
