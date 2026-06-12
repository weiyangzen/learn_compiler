# Research: sources/cmake/Source/CTest/cmCTestEmptyBinaryDirectoryCommand.cxx

## Purpose
Implements the `ctest_empty_binary_directory` script command used to delete an existing build tree safely before a dashboard run.

## Important APIs/Data Structures
The main exported function is `cmCTestEmptyBinaryDirectoryCommand(...)`. Internal helpers `TryToRemoveBinaryDirectoryOnce(...)` and `EmptyBinaryDirectory(...)` enforce deletion rules, use `cmsys::Directory` to enumerate entries, and return `cmsys::Status` or an error string.

## Control Flow
The command validates it received exactly one argument, then calls `EmptyBinaryDirectory`. That helper rejects suspiciously short paths, treats non-existent targets as success, requires a `CMakeCache.txt` sentinel to reduce accidental deletion risk, and retries actual removal up to five times with short delays. On failure, the command reports a fatal message through the makefile messenger but still returns `true` so the CMake command machinery treats the fatal diagnostic as the failure mechanism.

## Dependencies
Uses `cmSystemTools` for file checks and deletion, `cmsys::Directory` for traversal, and `cmExecutionStatus`/`cmMakefile`/`cmMessenger` for command diagnostics. It also depends on `cmDiagnostics` and `MessageType` for structured fatal reporting.

## Integration Points
This file is part of the CTest script-command layer. It integrates with dashboard scripts that need clean binary trees and with CMake’s command-status/error-reporting infrastructure rather than with XML-producing handlers.

## Risks
Deletion logic is intentionally conservative but still recursive and destructive once the cache-file guard passes. Symlink handling is careful for files versus directories, yet any unexpected filesystem permission issue or transient file lock can cause partial cleanup that the caller must interpret from the fatal message.

## Test/Build Signals
Runtime signals are the returned fatal diagnostic, retry behavior, and actual filesystem state after invocation. Build impact is limited and localized because the command has no class state.
