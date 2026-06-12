# Research: sources/gcc/gcc/incpath.cc

## Purpose
`incpath.cc` builds and normalizes the preprocessor's include-search chains. It collects user-specified include directories, environment-provided paths, target-specific extras, and standard GCC include directories, then merges them into the final `#include` and `#embed` search lists passed to cpplib.

## Important APIs/Data Structures
- `enum incpath_kind` from the header is used to segment chains into `INC_QUOTE`, `INC_BRACKET`, `INC_SYSTEM`, `INC_AFTER`, and `INC_EMBED`.
- File-local chain storage:
  - `static cpp_dir *heads[INC_MAX]`
  - `static cpp_dir *tails[INC_MAX]`
- Exported functions:
  - `split_quote_chain()`
  - `add_cpp_dir_path(cpp_dir *, incpath_kind)`
  - `add_path(char *, incpath_kind, int, bool)`
  - `register_include_chains(cpp_reader *, const char *, const char *, const char *, int, int, int)`
  - `get_added_cpp_dirs(incpath_kind)`
- Key helpers:
  - `add_env_var_paths`
  - `add_standard_paths`
  - `add_sysroot_to_chain`
  - `remove_duplicates`
  - `merge_include_chains`
  - `free_path`
- `target_c_incpath`
  - Two target hooks: `extra_pre_includes` and `extra_includes`.

## Control Flow
The operational entry point is `register_include_chains`. It determines the language-sensitive environment variable to consult, adds `CPATH` and language-specific include directories, invokes `target_c_incpath.extra_pre_includes`, optionally appends standard include directories through `add_standard_paths`, invokes `target_c_incpath.extra_includes`, then calls `merge_include_chains` and finally hands the resulting chains to `cpp_set_include_chains`.

`add_path` creates a `cpp_dir` node, normalizes trailing separators on DOS-like hosts, fills metadata such as system-ness and user-supplied origin, and appends it to the chosen chain via `add_cpp_dir_path`.

`add_standard_paths` walks `cpp_include_defaults`. For each candidate it may:
- translate configured GCC include prefixes via `iprefix`,
- prepend `sysroot` for sysrooted entries,
- relocate configured prefixes when the compiler itself has moved,
- append multilib or multiarch suffixes,
- then append the resulting path as a system include.

`merge_include_chains` is the normalization stage. It optionally expands `=` or `$SYSROOT` prefixes in user-supplied paths, concatenates system and after-system chains, removes duplicates, folds bracket includes onto system includes, folds quote includes onto bracket includes, separately deduplicates embed paths, and optionally prints the final search lists.

`split_quote_chain` implements the `-I-` style behavior where quote includes stop searching the source directory and reuse only the explicitly provided quote paths.

## Dependencies
- Preprocessor interfaces: `cpplib.h`, `cpp_reader`, `cpp_dir`, `cpp_options`, `cpp_set_include_chains`.
- GCC path/prefix helpers: `prefix.h`, `cppdefault.h`, `update_path`, `make_relative_prefix`, `cpp_include_defaults`.
- Host filesystem APIs: `stat`, inode/device comparison, directory mode tests, `getenv`.
- Target integration: `target.h` for extra include hooks.
- Internationalized diagnostics through `intl.h`.

## Integration Points
- Bridges command-line/environment include path inputs into cpplib's directory chain format.
- Target hooks can inject directories before or after standard include processing.
- `get_added_cpp_dirs` exposes the accumulated chains to other GCC code that needs to inspect the path configuration.
- Verbose mode emits the final search order to `stderr`, which is an important user-facing integration signal.

## Risks
- Duplicate elimination is filesystem-aware when inode/device data is available and canonical-name-based otherwise, so behavior can vary across hosts.
- The file mutates path strings for sysroot expansion and DOS slash cleanup; ownership assumptions matter because `free_path` later frees `path->name`.
- Incorrect merge order would change language semantics, especially around `-iquote`, system headers, and environment variables.
- Relocation, sysrooting, multilib, and multiarch logic interact in subtle ways and can silently skip directories when prerequisites are absent.

## Test/Build Signals
- User-visible diagnostics include warnings for missing include directories and verbose include search list dumps.
- Compile-time coupling is centered on cpplib and GCC path defaults; changes in `cpp_dir`, `default_include`, or hook definitions will break the build.
- Functional signals are mostly integration-level: wrong header resolution order, missed standard headers, or duplicate-directory warnings appearing unexpectedly.
