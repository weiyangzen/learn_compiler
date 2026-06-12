# Research: sources/autoconf/build-aux/install-sh

## Purpose

`install-sh` is a portable replacement for `install`, used when host systems lack a sufficiently compatible native implementation. It installs files, creates directories, preserves configurable ownership and mode settings, and supports backup and copy-on-change behavior.

## Important APIs/Data Structures

Important state includes tool override variables such as `CHGRPPROG`, `CHMODPROG`, `CHOWNPROG`, `CMPPROG`, `CPPROG`, `MKDIRPROG`, `MVPROG`, `RMPROG`, and `STRIPPROG`; mode-related variables `mode`, `mkdir_umask`, `copy_on_change`, and `is_target_a_directory`; and temporary names `dsttmp` and `rmtmp`. The script is mostly straight-line shell logic rather than named functions, but the internal decision tree around POSIX `mkdir -p` detection is a key behavior block.

## Control Flow

The script parses options for directory creation, group/user/mode changes, preservation, stripping, backup suffixes, destination specification, and target-directory enforcement. It resolves the destination, validates argument combinations, and distinguishes between directory-creation mode and file-install mode. For directory creation, it attempts to detect whether the host `mkdir -p` behaves in a sufficiently POSIX-compatible way; if not, it falls back to building the path component by component while tolerating races. For file installation, it sets a conservative umask, copies the source to a temp file in the destination directory, applies ownership/group/strip/mode operations to the temp file, optionally skips replacement under `-C` if metadata and content match, optionally backs up the existing destination, and finally renames the temp file into place with additional fallback logic if `mv -f` is weak or renaming over an existing file fails.

## Dependencies

The script depends on standard shell utilities and the overridable tool commands named above. It intentionally avoids assuming GNU coreutils behavior except where it probes for it. It is imported from Automake and is also refreshed by `fetch.pl`.

## Integration Points

Automake-generated makefiles frequently use `install-sh` when a portable install helper is needed. In this repository, `fetch.pl` refreshes it from the `automake` project, and `bootstrap` plus `automake --add-missing` can also install or copy it into build trees as needed.

## Risks

Portability is both the purpose and the main complexity. The script contains many compatibility branches for ancient or non-POSIX `mkdir`, `mv`, and `rm` implementations, so seemingly small edits can regress obscure platforms. It relies on temp files in the destination directory, meaning permission or filesystem anomalies surface late. The `-C` optimization compares both metadata and content and can misbehave if external tools do not match the expected output format.

## Test/Build Signals

Healthy behavior is visible through correct directory creation, final file modes/ownership, and atomic replacement of installed files. The script emits explicit diagnostics for missing sources, bad modes, missing destinations, and directory mismatches. Regression tests should cover `-d`, `-t`, `-T`, `-C`, backup suffixes, and races around already-created destination directories.
