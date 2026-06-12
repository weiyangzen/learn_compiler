# Research: sources/cmake/Source/CursesDialog/form/fld_max.c

## Purpose
Controls the maximum growth policy for dynamic fields in the bundled form library.

## Important APIs/Data Structures
The sole API is `set_max_field(FIELD*, int maxgrow)`. It updates `field->maxgrow` and the `_MAY_GROW` status bit based on whether the field is single-line or multi-line and whether `O_STATIC` is disabled.

## Control Flow
The function validates the field and non-negative limit, checks that a positive maximum is not smaller than the current dynamic size, stores the new limit, clears `_MAY_GROW`, and conditionally re-enables it if the field is allowed to grow further.

## Dependencies
Depends on `form.priv.h`, especially `Single_Line_Field`, `_MAY_GROW`, and `O_STATIC`. It works on dynamic geometry members maintained elsewhere.

## Integration Points
Dynamic field growth behavior in the form driver and rendering layer depends on this state. While the listed C++ code does not call this API directly, it relies on dynamic fields such as long-message forms and editable widgets behaving consistently.

## Risks
The semantics differ between single-line and multi-line fields, so callers can misconfigure limits if they do not understand which dimension growth applies to. The API also silently encodes “0 means unlimited”.

## Test/Build Signals
Runtime tests should cover static vs dynamic fields and both single-line and multi-line growth constraints. Build verification is straightforward because the file is self-contained.
