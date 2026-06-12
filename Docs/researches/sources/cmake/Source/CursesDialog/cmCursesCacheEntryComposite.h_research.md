# Research: sources/cmake/Source/CursesDialog/cmCursesCacheEntryComposite.h

## Purpose
Declares the composite row object used by the curses UI to represent one cache entry.

## Important APIs/Data Structures
- Important data members are `Label`, `IsNewLabel`, `Entry`, `Key`, `LabelWidth`, and `EntryWidth`.
- The class exposes constructors for generic and state-backed rows plus `GetValue`, and it grants `cmCursesMainForm` friendship for direct layout/control access.
- Move operations are allowed while copy operations are deleted, matching the unique ownership of widget resources.

## Control Flow
- The form layer creates one composite per cache entry, then uses the stored widget pointers to render and interact with each row.

## Dependencies
- Depends on forward declarations for the widget types and `cmState`, plus standard smart-pointer/string support.

## Integration Points
- Integrated tightly with `cmCursesMainForm`, which arranges and navigates these composites as the editable cache table.

## Risks
- The friend relationship and direct pointer ownership make the form/composite boundary pragmatic but tightly coupled.
- Any new cache-entry type usually requires coordinated changes here and in the widget set.

## Test/Build Signals
- Signal is whether the form can construct, keep, and interact with one composite per cache row without ownership or type mismatches.
