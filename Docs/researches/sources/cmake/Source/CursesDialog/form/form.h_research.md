# Research: sources/cmake/Source/CursesDialog/form/form.h

## Purpose
Defines the public API and core data structures of the bundled form library used by the curses frontend.

## Important APIs/Data Structures
Key structures are `_PAGE`, `FIELD`, `FIELDTYPE`, and `FORM`. The header also defines field and form option bitmasks, a large request-code enum space for `form_driver(...)`, builtin field-type externs, default-object externs, and the function prototypes for field/form/type operations.

## Control Flow
This header does not execute runtime logic, but it defines the state machine vocabulary that the rest of the library uses: posting, navigation, editing, scrolling, validation, and choice requests all depend on these constants and structures.

## Dependencies
Depends on generated `cmFormConfigure.h`, platform-specific curses-header selection, `eti.h`, and `stdarg.h`. It is the main compatibility boundary between the bundled implementation and any code expecting a `<form.h>`-like interface.

## Integration Points
`cmCursesStandardIncludes.h` includes this header, making it visible to all C++ widgets and forms. Every bundled `form/*.c` file also depends on the exact structure layouts and request codes defined here.

## Risks
The API exposes raw internal-looking structures directly, so ABI and layout stability matter. It also shadows or replaces system form headers, meaning include-path order and compatibility assumptions are critical.

## Test/Build Signals
The strongest signal is successful compilation and linkage of both the bundled form sources and the C++ curses UI against this header. Runtime validation spans virtually every curses interaction path.
