# Research: sources/automake/lib/ar-lib

## Purpose
Acts as a compatibility wrapper around Microsoft `lib.exe`, translating Automake/libtool-style archive operations into the flags and path conventions expected by the Windows librarian.

## Important APIs/Data Structures
Defines shell helpers `func_error`, `func_file_conv`, and `func_at_file`. Main state variables are `AR`, `action`, `archive`, and booleans `delete`, `extract`, `list`, `quick`, `replace`, `index`, `create`.

## Control Flow
The script first handles `--help`/`--version`, then parses optional `lib.exe` flags before the archive action. `func_file_conv` lazily chooses a path conversion mode (`mingw`, `cygwin`, or `wine`) based on `uname` and environment. The action string is decomposed character by character into semantic flags, validated for mutual exclusivity, and dispatched into delete, extract, replace/quick, or list branches. `@FILE` inputs are expanded member-by-member through `func_at_file`.

## Dependencies
Relies on POSIX shell, `uname`, `cmd`, `cygpath`, `winepath`, `cat`, `tr`, `sed`, and a Microsoft-compatible `lib.exe` exposed through `AR`.

## Integration Points
This helper is part of Automake’s distributed `lib` support set and is meant to be invoked by generated build rules when the archiver is Microsoft `lib.exe`. Its path-conversion logic mirrors the related wrapper in `sources/automake/lib/compile`.

## Risks
The wrapper only partially interprets action modifiers: `u` and `v` are explicitly ignored, and success depends on `lib.exe` behavior matching the script’s assumptions. Path conversion is environment-sensitive and can misbehave on unusual MSYS/MinGW/Cygwin setups. `@FILE` processing uses `eval set`, so malformed contents can affect shell word splitting.

## Test/Build Signals
The script exposes stable `--help` and `--version` outputs, emits “creating archive” notices for new archives, and exits on invalid action combinations. `scriptversion=2025-02-03.05` is a concrete freshness signal embedded in the build helper.
