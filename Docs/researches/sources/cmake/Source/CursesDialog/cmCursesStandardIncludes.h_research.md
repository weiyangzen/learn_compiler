# Research: sources/cmake/Source/CursesDialog/cmCursesStandardIncludes.h

## Purpose
Provides the shared include shim for curses/form usage across the CMake curses UI. It hides platform-specific preprocessor fixes needed before including `<form.h>`.

## Important APIs/Data Structures
There are no functions or classes here. The important artifacts are the HP-UX `_BOOL_DEFINED` workaround, Solaris `NOMACROS`/`NCURSES_NOMACROS` guards, and the final inclusion of `<form.h>`.

## Control Flow
Compile-time control flow selects platform-specific macro definitions before the form headers are parsed. This prevents header-level incompatibilities rather than affecting runtime behavior.

## Dependencies
Depends on `cmConfigure.h` for platform detection macros and on the system curses/form headers. It is the common dependency for nearly every widget and form class in this subset.

## Integration Points
All curses UI classes include this header instead of including curses/form headers directly. It therefore standardizes the compilation environment for both the C++ UI layer and the bundled form API calls.

## Risks
This file is part of the portability boundary; small macro changes can trigger subtle build failures on niche Unix platforms. Because it includes system `<form.h>`, include-order assumptions elsewhere can also matter.

## Test/Build Signals
The strongest signal is cross-platform compilation success, especially on Solaris and HP-UX variants mentioned in the guards. There is no direct runtime behavior to test.
