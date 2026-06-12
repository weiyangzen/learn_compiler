# Research: sources/cmake/Source/CursesDialog/cmCursesMainForm.h

## Purpose
Declares the main interactive form class for the curses-based CMake cache editor. It owns the UI projection of cache entries, command handling state, and the embedded `cmake` engine used for configure/generate operations.

## Important APIs/Data Structures
Public APIs cover `InitializeUI()`, `HandleInput()`, `Render(...)`, `LookForCacheEntry(...)`, `SetSearchMode(...)`, overloaded `UpdateStatusBar(...)`, `PrintKeys(...)`, `AddError(...)`, `Write()`, `Configure(...)`, `Generate()`, `LoadCache(...)`, and `UpdateProgress(...)`. Important data structures include `Entries`, `Fields`, `Outputs`, `LogForm`, `HelpMessage`, and the `cmake` instance.

## Control Flow
The header outlines a workflow where cache data is loaded, transformed into UI composites, rendered into a curses form, and then mutated through the event loop. Processing commands can write values back, invoke CMake core operations, and rebuild the UI from fresh cache state.

## Dependencies
Depends on STL containers, `cm::optional`, `cmCursesForm`, `cmStateTypes.h`, and forward declarations for `cmake`, `cmCursesCacheEntryComposite`, and `cmCursesLongMessageForm`. It sits at the seam between the UI layer and CMake core state management.

## Integration Points
Widgets call back into this class for `GetForm()` through the base, toolbar updates, and form-level navigation. External startup code instantiates it as the root form for `ccmake`, and progress/error callbacks from the embedded `cmake` instance feed back into its output-display methods.

## Risks
The header reveals a large responsibility surface in one class: rendering, input, cache synchronization, configure/generate orchestration, search, logging, and help. That concentration makes regressions easy when changing layout or processing logic.

## Test/Build Signals
Build signals include successful resolution of the forward-declared CMake core types and widget composites. Runtime validation requires broad interactive coverage because many public methods represent user-visible control paths.
