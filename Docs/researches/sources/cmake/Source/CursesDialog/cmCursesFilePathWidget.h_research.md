# Research: sources/cmake/Source/CursesDialog/cmCursesFilePathWidget.h

## Purpose
Declares a thin subclass representing editable cache entries whose values are file paths. The header exists mainly to give the UI type-specific construction points without duplicating path-widget behavior.

## Important APIs/Data Structures
The public surface is just the constructor plus deleted copy operations. All field storage, edit mode state, and completion state live in `cmCursesPathWidget` and its ancestors.

## Control Flow
No executable logic is present here; the file establishes a distinct C++ type that can be instantiated where `FILEPATH` behavior is desired. Runtime dispatch for editing still resolves to inherited virtuals unless overridden later.

## Dependencies
Includes `cmCursesPathWidget.h`, so it is part of the editable-string/path inheritance chain. It is also indirectly coupled to curses form APIs through that base class.

## Integration Points
Used by higher-level cache-entry construction code to differentiate file paths from directory paths at allocation time. The dedicated type keeps cache-entry-type to widget-type mapping explicit in the UI layer.

## Risks
Because the header declares no file-specific API, consumers must rely on construction-time type selection being correct. If a `FILEPATH` cache entry is accidentally represented by a plain path widget, behavior changes silently.

## Test/Build Signals
The key signal is successful compilation of the inheritance chain. Manual UI tests for file completion cover the practical effect of this type wrapper.
