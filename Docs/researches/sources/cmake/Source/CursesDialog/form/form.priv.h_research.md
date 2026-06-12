# Research: sources/cmake/Source/CursesDialog/form/form.priv.h

## Purpose
Provides internal macros, status-bit definitions, helper declarations, and normalization utilities for the bundled form implementation.

## Important APIs/Data Structures
Important definitions include form status bits like `_OVLMODE` and `_FCHECK_REQUIRED`, field bits like `_CHANGED` and `_NEWPAGE`, field-type bits like `_LINKED_TYPE`, `Normalize_Form`, `Normalize_Field`, `Get_Form_Window`, geometry helpers such as `Buffer_Length` and `Total_Buffer_Size`, and declarations for internal helpers like `_nc_Set_Form_Page(...)` and `_nc_Position_Form_Cursor(...)`.

## Control Flow
This header shapes compile-time and runtime behavior across the form sources by standardizing default-object substitution, selectability checks, and status-bit interpretation. The internal helper declarations define the call graph edges used by current-field, cursor, and posting logic.

## Dependencies
Depends on `mf_common.h` and `form.h`. It is included by essentially every bundled form implementation file in the listed subset.

## Integration Points
All form C files use these macros to validate arguments, interpret state, and call internal routines. The C++ layer depends indirectly on many of these invariants because widget and form operations call the public functions implemented on top of them.

## Risks
This file is a concentration point for internal contracts; small macro or status-bit changes can ripple across navigation, rendering, validation, and memory management. The normalization macros also hide null handling that callers may forget is happening.

## Test/Build Signals
Build success across the bundled form sources is the immediate signal. Runtime validation is indirect but broad because nearly every form operation uses at least one macro or helper declared here.
