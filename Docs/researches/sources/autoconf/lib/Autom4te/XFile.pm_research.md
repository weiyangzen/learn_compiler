# Research: sources/autoconf/lib/Autom4te/XFile.pm

## Purpose
`Autom4te::XFile` extends `IO::File` with fail-fast filehandle operations tailored for Autoconf tooling, plus platform-specific normalization such as CRLF-to-LF input translation and cautious locking diagnostics.

## Important APIs/Data Structures
Important methods are `new`, `open`, `close`, `getline`, `getlines`, `name`, `lock`, `seek`, and `truncate`. The module inherits from `IO::File`, exports `IO::File` symbols plus imported `Fcntl` constants when available, and stores the opened path name in the filehandle's typeglob hash slot under `autom4te_xfile_file`.

## Control Flow
`new` allocates an `IO::File` handle and optionally opens it immediately. `open` remembers the target name, delegates to `IO::File::open`, fatal-exits on failure, and enables `binmode` for write-like modes to avoid CRLF output corruption on Windows. `close` treats some close failures as subprocess-status failures via `Autom4te::FileUtils::handle_exec_errors`. `getline` normalizes CRLF on input, `getlines` repeatedly calls it, `lock` downgrades certain unsupported-lock failures unless running under parallel `make`, and `seek`/`truncate` convert low-level failures into fatal diagnostics.

## Dependencies
It uses `Errno`, `Exporter`, `IO::File`, `Autom4te::ChannelDefs`, `Autom4te::Channels`, and `Autom4te::FileUtils`. Optional constant export depends on `Fcntl`.

## Integration Points
This module is the preferred file abstraction for other Autom4te modules that want stronger error handling than raw `IO::File`. `Autom4te::FileUtils::contents` uses it for slurping files, and `Autom4te::C4che` can rely on its richer file object methods during cache save/load.

## Risks
Locking behavior is intentionally environment-sensitive: unsupported locks are tolerated unless `MAKEFLAGS` suggests parallel builds, which can make failures appear only under certain orchestration. The typeglob-hash trick for storing file names is a Perl-specific implementation detail. `close` conflates plain file I/O errors with failed pipe-command exit statuses, which is useful but subtle.

## Test/Build Signals
Signals include fatal diagnostics on failed open/seek/truncate, normalized line endings when reading CRLF files, and conditional lock failures that escalate under `make -j` or `make -P` environments with unusable file locking.
