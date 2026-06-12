# Research: sources/autoconf/lib/Autom4te/FileUtils.pm

## Purpose
`Autom4te::FileUtils` centralizes common file and subprocess utilities used by autom4te-related tools: locating files, reading contents, updating generated outputs, wrapping process execution, and coping with case-insensitive filesystems.

## Important APIs/Data Structures
Key functions are `find_file`, `mtime`, `update_file`, `handle_exec_errors`, `xqx`, `xsystem`, `xsystem_hint`, `contents`, `dir_has_case_matching_file`, `reset_dir_cache`, and `set_dir_cache_file`. The module exposes a non-exported but externally readable `$subsecond_mtime` capability flag and maintains `%_directory_cache` for directory-entry snapshots used during case-sensitive existence checks.

## Control Flow
`find_file` implements GNU M4-like search order: current path first, then include directories, with `?` marking optional lookups. `update_file` branches between stdout passthrough, unchanged-file elision, backup-and-replace, and create-new behavior while emitting `note` diagnostics. The subprocess helpers run a command, clear `$!`, then delegate exit/status interpretation to `handle_exec_errors`. `contents` slurps a file through `Autom4te::XFile`. The case-matching helpers lazily cache directory entries and reuse them until explicitly reset.

## Dependencies
It uses `IO::File`, `File::Compare`, `File::Copy`, optionally `Time::HiRes`, and Autoconf-local diagnostics from `Autom4te::Channels` and `Autom4te::ChannelDefs`. `contents` depends on `Autom4te::XFile` even though the module only references it at call time.

## Integration Points
This module is shared infrastructure for generated-file update paths and external command execution. `Autom4te::XFile` reuses `handle_exec_errors` when close failures actually reflect subprocess failures on pipes, and higher-level tools can use `find_file` to mirror GNU M4 include semantics.

## Risks
The module mixes file, directory, and process concerns, so callers must understand side effects like backup-file creation and fatal exits. The cached directory view can go stale unless `reset_dir_cache` or `set_dir_cache_file` is used after mutations. `xqx` runs a shell command string rather than argv-safe execution, which inherits shell-quoting risk from the caller.

## Test/Build Signals
Signals include `note` messages for created/updated/unchanged outputs, fatal diagnostics that preserve subprocess exit status, and `mtime` behavior changing based on `Time::HiRes` availability. Case-sensitive file checks are meaningful on HFS+/similar filesystems where plain `-f` is misleading.
