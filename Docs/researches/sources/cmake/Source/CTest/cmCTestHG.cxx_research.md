# Research: sources/cmake/Source/CTest/cmCTestHG.cxx

## Purpose
Implements Mercurial-backed update, revision parsing, and local modification discovery for CTest dashboard updates.

## Important APIs/Data Structures
Key methods are `GetWorkingRevision()`, `NoteOldRevision()`, `NoteNewRevision()`, `UpdateImpl()`, `LoadRevisions()`, and `LoadModifications()`. Nested parser helpers are `IdentifyParser`, `StatusParser`, and `LogParser`, the last of which mixes `OutputLogger` with `cmXMLParser` to parse templated `hg log` XML.

## Control Flow
The update path runs `hg pull -v` and then `hg update -v` with user-specified update options. Revision loading builds an XML template for `hg log --removed -r old:new --template ...`, wraps the stream in synthetic `<log>` tags, and lets `LogParser` convert each `<logentry>` into `DoRevision(...)` calls. Modification loading separately runs `hg status` and maps selected status letters to `DoModification(PathModified, path)`.

## Dependencies
Depends on `cmCTestGlobalVC` and `cmCTestVC` for common update infrastructure, `cmXMLParser` for parsing templated Mercurial output, `cmsys::RegularExpression` for identify/status parsing, and `cmMakefile`/`cmSystemTools` for configuration and command execution.

## Integration Points
This backend is selected when the update handler operates on an HG repository. It honors generic `CTEST_UPDATE_OPTIONS` plus `CTEST_HG_UPDATE_OPTIONS` and feeds revision/modification state back into the shared global-VC XML writer.

## Risks
The file contains an explicit TODO noting that the XML templating approach is imprecise: paths containing spaces and XML escaping from Mercurial templates are known weak spots. Status parsing also coalesces several Mercurial states into generic “modified” dashboard entries.

## Test/Build Signals
Runtime verification comes from old/new revision logging, successful `hg pull/update` execution, and parsed update XML. Build correctness depends on the inherited parser/logging framework and XML parser callbacks staying compatible.
