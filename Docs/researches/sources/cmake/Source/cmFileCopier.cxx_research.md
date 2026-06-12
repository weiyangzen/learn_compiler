# Research: sources/cmake/Source/cmFileCopier.cxx

## Purpose
This file implements the reusable file-copy/install traversal engine behind `file(COPY ...)` and related installer behavior. It parses copy specifications, applies pattern or regex-based match rules, manages permissions, recreates symlinks, optionally follows symlink chains, and recursively installs files and directories into a destination tree.

## Important APIs/Data Structures
- `cmFileCopier::Run` is the high-level execution entry point after construction with `cmExecutionStatus` and a command name.
- `Parse`, `CheckKeyword`, and `CheckValue` implement a small state machine over arguments using the `Doing` mode enum.
- `MatchRule`, `MatchProperties`, `CollectMatchProperties`, and `CurrentMatchRule` drive include/exclude and permission behavior for PATTERN/REGEX matches.
- `Install`, `InstallFile`, `InstallDirectory`, `InstallSymlink`, and `InstallSymlinkChain` form the recursive install pipeline.
- Permission helpers include `DefaultFilePermissions`, `DefaultDirectoryPermissions`, `GetDefaultDirectoryPermissions`, `CheckPermissions`, and `SetPermissions`.
- The implementation relies on instance state such as `Files`, `FilesFromDir`, `Destination`, `FilePermissions`, `DirPermissions`, `UseSourcePermissions`, `MatchlessFiles`, `Always`, and `FollowSymlinkChain`.

## Control Flow
- `Run` calls `Parse`, then resolves each listed input path relative to either `FILES_FROM_DIR`, the current source directory, or the absolute input path.
- For each source, it computes destination naming via `ToName`, then calls `Install`.
- `Install` rejects empty paths, collects match properties, skips excluded inputs, short-circuits same-file copies, optionally duplicates symlink chains, and then dispatches to symlink, directory, file, or missing-file handlers.
- `InstallSymlinkChain` walks linked targets one step at a time, reproducing each symlink in the destination path before continuing down the chain.
- `InstallFile` decides whether copying is necessary based on timestamps when `Always` is false, copies the file, preserves modification time when needed, and sets final permissions.
- `InstallDirectory` ensures the destination directory exists, computes safe temporary permissions for recursive descent, traverses children with `cmsys::Directory`, recursively installs each entry, and finally applies the requested directory permissions.

## Dependencies
- Uses `cmSystemTools` for almost all filesystem operations, symlink handling, path operations, and permission changes.
- Uses `cmExecutionStatus` and `cmMakefile` for error reporting, current directory resolution, and default install-directory permission lookup.
- Uses `cmFileTimes` to compare and copy timestamps, `cmFSPermissions` for symbolic permission parsing, and `cmsys::Directory` plus `cmsys::Glob` for traversal and pattern support.

## Integration Points
- `cmFileCommand.cxx` constructs `cmFileCopier` for the `COPY` subcommand, and related installer code can reuse the same engine through subclassing or shared interfaces.
- The virtual-looking hooks implied by methods such as `ToName`, `ReportMissing`, and `ReportCopy` support reuse by different higher-level copy/install commands with slightly different policy.
- Permission behavior integrates with `CMAKE_INSTALL_DEFAULT_DIRECTORY_PERMISSIONS` via the active makefile.

## Risks
- Recursive copy behavior combines pattern filtering, symlink duplication, timestamp preservation, and permission changes, so small changes can produce large behavioral regressions in install trees.
- Cross-platform permission handling is subtle, especially on Windows where cross-compiling mode stores `mode_t` in an NTFS alternate stream before calling `SetPermissions`.
- The parser is hand-rolled stateful logic rather than `cmArgumentParser`, so adding options requires careful updates to both keyword and value-state handling.
- `MatchlessFiles` defaults affect whether unmatched non-directories are excluded, which is easy to misunderstand during maintenance.

## Test/Build Signals
- Strong tests should cover `FILES_FROM_DIR`, `PATTERN` and `REGEX` filtering, `FILES_MATCHING`, explicit permissions, source-permission propagation, symlink duplication, followed symlink chains, directory recursion, and missing-file errors.
- Platform-sensitive tests are important for Windows permission handling and for symlink behavior on filesystems with varying support.
- Build signals include compatibility with `cmSystemTools`, `cmFileTimes`, and any class members declared in the corresponding header that this implementation assumes exist.
