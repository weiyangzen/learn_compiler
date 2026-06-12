# Research: sources/ccache/src/ccache/context.hpp

## Purpose
`context.hpp` defines `Context`, the central mutable state container for a single ccache invocation. It aggregates parsed arguments, configuration, working-directory information, storage access, manifest state, include hashes, temporary-file bookkeeping, and runtime flags shared across the compilation pipeline.

## Important APIs/data structures
- Public methods:
  - `Context(const std::filesystem::path& ccache_exe_dir = {})`
  - `~Context()`
  - `initialize(...)`
  - `ignore_options() const`
  - `set_ignore_options(...)`
  - `register_pending_tmp_file(...)`
- Notable public fields:
  - `ArgsInfo args_info`
  - `Config config`
  - `actual_cwd`, `apparent_cwd`
  - `orig_args`
  - `included_files`
  - `diagnostics_color_failed`
  - `i_tmpfile`, `cpp_stderr_data`
  - `ignore_header_paths`
  - `storage`
  - `manifest`
  - optional `inode_cache`
  - `time_of_invocation`
  - `compiler_pid`
  - `hash_debug_files`
  - `original_umask`
  - `auto_depend_mode`
- Private cleanup state:
  - `m_ignore_options`
  - `m_pending_tmp_files`

## Control flow
- The class is designed to be constructed early, initialized once, then mutated throughout the direct-mode, preprocessor-mode, and compile/fallback phases.
- Temporary-file registration and ignore-option parsing are explicit methods because they affect cleanup and hash policy shared across many call sites.
- The friend declaration for `SignalHandler` shows that signal handling interacts directly with private pending-temp-file cleanup state.

## Dependencies
- Includes major subsystem types: `argsinfo.hpp`, `config.hpp`, `core/manifest.hpp`, `hash.hpp`, `storage/storage.hpp`, args/bytes/filestream/time utilities, and optional `inodecache.hpp`.
- Uses filesystem, unordered maps, vectors, optionals, and POSIX `pid_t`/`mode_t`.

## Integration points
- `ccache.cpp` treats `Context` as the shared object passed through nearly every helper.
- Storage, manifest, result retrieval, dependency parsing, logging, and signal handling all coordinate through this structure.
- Optional inode-cache support is compiled in behind `INODE_CACHE_SUPPORTED`.

## Risks
- The class exposes many mutable public fields, which simplifies orchestration but weakens encapsulation and increases the chance of implicit invariants.
- The comment block marking signal-handler-touched variables is a maintenance-critical boundary; adding fields there incorrectly can introduce races or unsafe signal behavior.
- Embedding `storage::Storage` and `Config` directly means constructor order and initialization timing matter.

## Test/build signals
- This header is foundational. Compile issues here cascade widely.
- Regression tests should focus on initialization state, ignore-option handling, temporary-file cleanup, and signal-handler interactions.
