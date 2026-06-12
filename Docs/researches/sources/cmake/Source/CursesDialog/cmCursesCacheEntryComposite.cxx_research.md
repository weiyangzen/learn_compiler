# Research: sources/cmake/Source/CursesDialog/cmCursesCacheEntryComposite.cxx

## Purpose
Implements the composite UI object that bundles the label, “new entry” marker, and the type-specific editor widget for one cache entry row in `ccmake`.

## Important APIs/Data Structures
- Constructors either create a generic placeholder row or inspect `cmState` to build a type-appropriate entry widget.
- The implementation chooses among `cmCursesBoolWidget`, `cmCursesPathWidget`, `cmCursesFilePathWidget`, `cmCursesOptionsWidget`, and `cmCursesStringWidget` based on the cache entry type and `STRINGS` property.
- `GetValue` exposes the label text; the actual entry widget is held in the `Entry` unique pointer.

## Control Flow
- The typed constructor reads the cache value and type from `cmState`, creates the fixed label and new-entry marker, and then switches on `cmStateEnums::*` to select the correct editor widget.
- String entries with a `STRINGS` property become an options widget; plain strings remain a free-form string widget.
- Undefined cache entries trigger `cmSystemTools::Error`, while unsupported types currently fall through with only a TODO comment.

## Dependencies
- Depends on the widget subclasses, `cmState`, `cmList`, `cmSystemTools`, and standard smart-pointer utilities.

## Integration Points
- This class is a key integration seam between the cache model (`cmState`) and the concrete curses widgets rendered in `cmCursesMainForm`.

## Risks
- Type selection is central risk: a wrong widget choice makes the cache row hard or impossible to edit correctly.
- Unsupported or uninitialized entry types currently have weak handling, which can turn cache inconsistencies into UI oddities.

## Test/Build Signals
- Signals include correct widget selection per cache-entry type, visible new-entry markers, and successful propagation of cache values into the interactive row.
