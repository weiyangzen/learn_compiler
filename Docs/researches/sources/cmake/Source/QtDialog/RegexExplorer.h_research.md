# Research: sources/cmake/Source/QtDialog/RegexExplorer.h

## Purpose
Declares the regex exploration dialog used to inspect `cmsys::RegularExpression` behavior.

## Important APIs/Data Structures
- `RegexExplorer` inherits `QDialog` and generated `Ui::RegexExplorer`.
- Declares slots for regex text, input text, selected capture index, and match-all toggle changes.
- Stores parser state, current text/regex strings, and match status.

## Control Flow
The header shows a UI-driven reactive dialog: user edits feed slots, which update parser state and displayed matches.

## Dependencies
- Includes `cmsys/RegularExpression.hxx`, Qt dialog types, and `ui_RegexExplorer.h`.

## Integration Points
Used only by the Tools menu action in `CMakeSetupDialog`.

## Risks
The dialog’s semantics are tightly coupled to `cmsys::RegularExpression`, so callers should not mistake it for a generic Qt regex tester.

## Test/Build Signals
This header is MOC-processed and compiled into the GUI library. Slot wiring through generated UI is the key build-time validation.
