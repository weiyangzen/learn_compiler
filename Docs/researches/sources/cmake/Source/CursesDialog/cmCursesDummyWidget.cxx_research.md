# Research: sources/cmake/Source/CursesDialog/cmCursesDummyWidget.cxx

## Purpose
Implements a placeholder widget used when the cache view has no real editable entry. It gives the form layer a concrete `cmCursesWidget` instance that occupies a field but never consumes input.

## Important APIs/Data Structures
The constructor delegates field creation to `cmCursesWidget` and sets `Type` to `cmStateEnums::INTERNAL`. `HandleInput(int&, cmCursesMainForm*, WINDOW*)` always returns `false`, signalling that navigation should be handled by the parent form.

## Control Flow
Construction creates the backing curses field and marks the widget as internal. During interaction, every input event falls through immediately, which keeps the empty-cache screen passive.

## Dependencies
Depends on `cmCursesDummyWidget.h`, base widget behavior from `cmCursesWidget`, and cache-entry typing from `cmStateTypes.h`. It inherits all form-field allocation and destruction semantics from the base class.

## Integration Points
`cmCursesMainForm::InitializeUI()` installs this widget inside the synthetic `"EMPTY CACHE"` composite. The internal type prevents it from being treated like a normal editable cache entry.

## Risks
Because it relies entirely on inherited field lifetime, any mismatch between the empty-entry composite and form posting logic would surface here as a dead or dangling field. Returning `false` for all keys also means the parent form must remain robust when no meaningful current widget exists.

## Test/Build Signals
The primary runtime signal is the empty-cache path in `cmCursesMainForm`. A successful build plus manual launch with an empty or filtered-out cache should show a stable, non-editable placeholder row.
