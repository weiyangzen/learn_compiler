# Research: sources/automake/lib/Automake/FileUtils.pm

## Purpose
Provides shared file and process helpers for Automake’s Perl code, covering file lookup, timestamp inspection, atomic-ish replacement, subprocess execution, file slurping, and case-sensitive existence checks.

## Important APIs/Data Structures
Exported functions are `find_file`, `mtime`, `update_file`, `handle_exec_errors`, `xqx`, `xsystem`, `xsystem_hint`, `contents`, `dir_has_case_matching_file`, `reset_dir_cache`, and `set_dir_cache_file`. `%_directory_cache` memoizes directory listings. `$subsecond_mtime` advertises whether `Time::HiRes::stat` is available.

## Control Flow
`find_file` follows GNU M4 lookup order: current path first, then include directories for non-absolute names, with `?` marking optional files. `update_file` compares source and destination, preserves timestamps by deleting unchanged temporaries, and otherwise backs up existing outputs before moving replacements into place. `handle_exec_errors` decodes `$?` via POSIX wait macros and escalates through Automake diagnostics. `contents` opens files through `Automake::XFile`, then slurps them.

## Dependencies
Uses `IO::File`, `File::Spec`, `File::Compare`, `File::Copy`, and optional `Time::HiRes`. Diagnostics and verbosity come from `Automake::Channels` and `Automake::ChannelDefs`. `contents` depends on `Automake::XFile`.

## Integration Points
`Automake::XFile` calls `handle_exec_errors` during close failures. Any Automake parser or generator that needs robust subprocess invocation or file replacement can use these helpers; this module is distributed by `sources/automake/lib/Automake/local.mk`.

## Risks
`update_file` is not fully transactional because backup and move happen in separate operations. Directory-cache correctness depends on callers invoking `reset_dir_cache` or `set_dir_cache_file` when filesystem state changes. `xqx` shells out through backticks, so command quoting remains the caller’s responsibility.

## Test/Build Signals
The module emits `note`/`verb` messages on unchanged, created, or updated outputs, which are useful build-time signals. Optional high-resolution timestamp support is feature-detected at load time. Inclusion in `dist_perllib_DATA` shows it is part of the shipped runtime library set.
