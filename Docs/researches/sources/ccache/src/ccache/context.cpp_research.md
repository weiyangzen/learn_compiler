# Research: sources/ccache/src/ccache/context.cpp

## Purpose
`context.cpp` implements the lifecycle and temporary-file management of `Context`, the per-invocation execution state object used by ccache. It initializes working-directory state, storage, optional inode cache, logging/config-derived ignore lists, umask handling, and cleanup paths that must remain safe even under signal handling.

## Important APIs/data structures
- `Context::Context(const fs::path& ccache_exe_dir)`: initializes CWD fields, storage, optional inode cache, and invocation timestamp.
- `void Context::initialize(util::Args&& compiler_and_args, const std::vector<std::string>& cmdline_config_settings)`: populates `orig_args`, reads config, initializes logging, derives ignore lists, and applies configured umask.
- `~Context()`: removes pending temp files.
- `register_pending_tmp_file`, `unlink_pending_tmp_files`, `unlink_pending_tmp_files_signal_safe`, `set_ignore_options`.
- Uses `SignalHandlerBlocker` when mutating pending-temp-file state.

## Control flow
- Constructor eagerly captures:
  - `actual_cwd` from `fs::current_path()`;
  - `apparent_cwd` via `util::apparent_cwd`;
  - `storage(config, ccache_exe_dir)`;
  - optional `inode_cache(config)`;
  - `time_of_invocation`.
- `initialize` moves compiler args into `orig_args`, calls `config.read`, initializes logging based on config, expands ignore-header paths and ignore options, and applies configured umask after logging initialization but before other cache-path creation.
- `register_pending_tmp_file` blocks the signal handler and appends a path to `m_pending_tmp_files`.
- `unlink_pending_tmp_files_signal_safe` iterates pending files in reverse and calls raw `unlink` without clearing the vector, preserving signal safety.
- `unlink_pending_tmp_files` performs regular removal with logging suppressed and clears the list.
- `set_ignore_options` accepts literal options or suffix wildcards only; malformed patterns are skipped with a log message.

## Dependencies
- Internal: `context.hpp`, `hashutil.hpp`, `signalhandler.hpp`.
- Utilities: file/filesystem/path/string/time/process/logging helpers and Windows compatibility shims.
- POSIX `unlink` for signal-safe cleanup.

## Integration points
- `ccache.cpp` constructs and initializes `Context` at the start of each compilation.
- Temporary preprocessor/CUDA chunk files are registered through `register_pending_tmp_file` and cleaned here.
- `Config`, `storage::Storage`, and optional `InodeCache` are embedded members configured by this implementation.

## Risks
- Signal-safety constraints are narrow and explicit. Any future expansion of `unlink_pending_tmp_files_signal_safe` beyond raw-safe operations risks undefined behavior during signal handling.
- Cleanup order matters because temporary files are removed in reverse registration order; callers may implicitly depend on that.
- `set_ignore_options` silently drops malformed patterns, which is user-friendly but can hide misconfiguration.

## Test/build signals
- The separation between signal-safe and normal cleanup suggests targeted tests around temp-file registration and cleanup behavior.
- Initialization sequencing around umask and logging is semantically important and should be regression-tested if config/logging behavior changes.
