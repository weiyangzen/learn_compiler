# Research: sources/gcc/install-sh

## Purpose
This shell script is a portable `install` replacement for programs, data files, and directories. It aims to emulate common BSD/POSIX install behavior while working across older or inconsistent Unix environments.

## Important APIs/Data Structures
The interface is command-line driven. Supported modes include file install, multi-source-to-directory install, `-t DIRECTORY`, and directory creation with `-d`. Important options are `-C` for copy-on-change, `-g`/`-o`/`-m`/`-s` for group/owner/mode/strip handling, and `-T` to forbid treating the destination as a directory. Behavior is parameterized by environment overrides such as `CHMODPROG`, `CPPROG`, `MKDIRPROG`, `MVPROG`, and `STRIPPROG`.

## Control Flow
The script parses arguments, determines whether it is creating directories or installing files, then validates and normalizes source/destination paths. It computes umask-sensitive temp-file and mkdir behavior, probes whether `mkdir -p` is sufficiently POSIX-compatible, and falls back to a manual step-by-step directory creation path when necessary. For file installs it copies into a temp file, applies ownership/group/strip/mode changes, optionally skips replacement when `-C` finds no content or metadata change, and finally renames or manually replaces the destination with cleanup traps guarding temporary artifacts.

## Dependencies
Runtime dependencies are standard shell utilities: `cp`, `mv`, `rm`, `mkdir`, `cmp`, `chmod`, `chown`, `chgrp`, `strip`, `basename`, `dirname`, `ls`, `expr`, and `sed`, all overrideable through environment variables. The script assumes `/bin/sh`-level portability and intentionally contains compatibility logic for nonconforming `mkdir` and `mv` implementations.

## Integration Points
This script is a build-system support tool used by makefiles and configure-generated rules when a reliable system `install` is unavailable or behaviorally inconsistent. It integrates with packaging and staged installs through standard destination and permission arguments.

## Risks
The script carries substantial platform-compatibility complexity, so edge cases cluster around directory creation, rename semantics, ownership changes, and copy-on-change comparisons. The manual fallback path uses shell quoting and `eval`, which increases sensitivity to path handling bugs. The documented placeholder around big portability assumptions means unusual filesystems or antique utilities can still behave differently.

## Test/Build Signals
The built-in `--help` and `--version` paths are explicit verification hooks. The many branches around `mkdir -p` probing, `-C` optimization, `-d` mode handling, and temp-file rename fallback provide concrete integration-test scenarios for build portability.
