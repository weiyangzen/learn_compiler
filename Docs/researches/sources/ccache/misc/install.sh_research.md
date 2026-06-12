# Research: sources/ccache/misc/install.sh

## Purpose
This is the installer shipped inside POSIX binary release archives. It installs the binary, patches embedded default paths, and copies documentation and the man page into GNU-style directories.

## Important APIs/Data Structures
- Command-line options: `--prefix`, `--exec-prefix`, `--bindir`, `--datarootdir`, `--docdir`, `--libexecdir`, `--mandir`, `--sysconfdir`, `--destdir`, `-h/--help`.
- Environment input: `PYTHON`.
- Static doc file list: GPL/license/manual/news/readme documents.

## Control Flow
The script parses options, computes derived install directories, validates the Python interpreter, creates target directories, runs `patch-binary.py` to rewrite embedded `libexecdir` and `sysconfdir` defaults in the release binary, installs docs and the man page, and prints progress messages.

## Dependencies
It depends on `patch-binary.py`, the bundled `ccache` binary, documentation files, and a Python interpreter available as `python3` by default.

## Integration Points
- Copied into POSIX release archives by `ci/prepare-release`.
- Invoked directly or via `Makefile.posix-binary-release`.

## Risks
Binary patching assumes the compiled binary contains padded placeholders of fixed size for the default paths. If the binary layout or placeholder scheme changes, installation can silently produce a misconfigured executable.

## Test/Build Signals
The script’s own completion messages and the smoke tests in `ci/prepare-release` that run the installed binary are the strongest signals.
