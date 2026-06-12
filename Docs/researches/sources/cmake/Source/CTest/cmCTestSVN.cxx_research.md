# Research: sources/cmake/Source/CTest/cmCTestSVN.cxx

## Purpose
This file implements CTest's Subversion update driver. It discovers root and external repositories, performs `svn update`, collects local modifications, parses revision history from XML log output, and writes SVN-specific metadata for dashboard submission.

## Important APIs/Data Structures
- `cmCTestSVN` extends `cmCTestGlobalVC`.
- `SVNInfo` tracks per-repository local path, URL, root URL, base path under the repository root, and old/new revisions.
- `Repositories` is a `std::list<SVNInfo>` so element addresses stay stable; `RootInfo` points into that list.
- Parser helpers include `InfoParser`, `UpdateParser`, `LogParser`, `StatusParser`, and `ExternalParser`.
- Core methods are `CleanupImpl`, `LoadRepositories`, `LoadInfo`, `NoteOldRevision`, `NoteNewRevision`, `UpdateImpl`, `RunSVNCommand`, `LoadRevisions`, `LoadModifications`, and `WriteXMLGlobal`.

## Control Flow
- `LoadRepositories` lazily seeds the repository list with the root and any externals discovered via `svn status`.
- `NoteOldRevision` and `NoteNewRevision` query `svn info` for each repository, logging revisions and deriving `Base` by stripping `Root` from `URL` when possible.
- `UpdateImpl` builds `svn update` with user options and nightly revision pinning, then parses path statuses into CTest directory/file change state.
- `LoadRevisions` runs `svn log --xml -v` per repository over the old/new revision range and lets `LogParser` feed `DoRevisionSVN`.
- `DoRevisionSVN` may guess the repository base path from changed paths when SVN metadata was insufficient, and suppresses redundant reporting of the old revision for externals.
- `LoadModifications` runs `svn status` and records local modified/conflicting files.

## Dependencies
- Depends on the generic VC framework, XML parsing/writing, regex parsing, and makefile configuration variables such as `CTEST_SVN_OPTIONS` and update options.
- Uses `cmCTest::DecodeURL` and path utilities to map repository paths back into local workspace-relative paths.

## Integration Points
- Supplies update and revision data to the dashboard update handler via the base class.
- `WriteXMLGlobal` adds an SVN-specific `SVNPath` element derived from the root checkout base.
- Handles Subversion externals explicitly, which is a key integration detail for multi-repository dashboards.

## Risks
- Correct base-path derivation is essential; if `Root` is absent or misleading, path mapping depends on heuristic guessing from changed files.
- XML log parsing assumes `svn log --xml -v` output remains stable.
- Externals and nested repositories increase complexity and make update/revision boundaries easier to mis-handle.

## Test/Build Signals
- Distinct parsers and logging prefixes make command-level fixture tests practical.
- Nightly-mode revision selection and external repository discovery are high-value integration scenarios.
- `WriteXMLGlobal` exposes an SVN-only submission artifact that should remain stable for dashboard consumers.
