# Research: sources/cmake/Source/CTest/cmCTestBZR.cxx

## Purpose
Implements Bazaar (`bzr`) source-control integration for CTest update handling. It records old/new revisions, parses update status and revision history, and translates Bazaar output into CTest's generic update and XML-reporting model.

## Important APIs/Data Structures
- Constructor sets `PriorRev` to `Unknown` and disables Bazaar progress bars through `BZR_PROGRESS_BAR=none`.
- `LoadInfo()`, `NoteOldRevision()`, and `NoteNewRevision()` capture repository URL and revision numbers.
- `UpdateImpl()` runs `bzr pull`.
- `LoadRevisions()` runs `bzr log -v -r ... --xml`.
- `LoadModifications()` runs `bzr status -SV`.
- Nested parsers `InfoParser`, `RevnoParser`, `LogParser`, `UpdateParser`, and `StatusParser` translate specific Bazaar output formats into `Revision`, `Change`, `Dirs`, and local-modification state.
- `cmBZRXMLParserUnknownEncodingHandler()` patches Expat for encodings seen in Bazaar XML output.

## Control Flow
The update lifecycle is split across the virtual-control base hooks. `NoteOldRevision()` and `NoteNewRevision()` call `LoadInfo()`, which sequentially runs `bzr info` and `bzr revno`. `UpdateImpl()` gathers user update options and executes `bzr pull` against the stored repository URL, parsing update output to mark updated/conflicting files by directory.

For dashboard reporting, `LoadRevisions()` computes the `old..new` revision range, runs XML log output, and has `LogParser` feed each parsed revision plus its file changes into `DoRevision()`. `LoadModifications()` separately inspects working-tree modifications and calls `DoModification()` for conflicting or locally modified paths.

## Dependencies
- `cmCTestGlobalVC`/`cmCTestVC` base classes for child process execution and revision bookkeeping.
- Expat via `cmXMLParser` for Bazaar XML logs.
- Regex matching via `cmsys::RegularExpression`.
- `cmSystemTools` for environment and path normalization.

## Integration Points
- Consumes `CTEST_UPDATE_OPTIONS` / `CTEST_BZR_UPDATE_OPTIONS`.
- Reports through `DoRevision`, `DoModification`, `Dirs`, and inherited XML/update machinery in the CTest VC framework.
- Uses CTest logging channels for dashboard-visible progress.

## Risks
- Bazaar output formats are parsed with line regexes and XML field assumptions; client-version drift would break this file quickly.
- The encoding workaround is bespoke and limited to a few names.
- Revision-range logic assumes numeric revnos and treats old>new as a no-op.

## Test/Build Signals
Useful signals include successful parsing of `bzr info`, `bzr revno`, `bzr pull`, `bzr status -SV`, and XML `bzr log` output. Good tests should cover conflicts, modified files, renamed/symlink entries, unknown encodings, and empty/no-op revision ranges.
