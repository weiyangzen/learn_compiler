# Research: sources/cmake/Source/CursesDialog/form/fld_ftchoice.c

## Purpose
Registers next/previous choice callbacks on a field type so the form driver can enumerate valid values for that type.

## Important APIs/Data Structures
`set_fieldtype_choice(FIELDTYPE*, bool (*next_choice)(FIELD*, const void*), bool (*prev_choice)(FIELD*, const void*))` stores the callbacks and marks `_HAS_CHOICE` on the type.

## Control Flow
The function validates that the type and both callbacks are non-null, mutates the type metadata, and returns an ETI status code. There is no execution path beyond registration.

## Dependencies
Depends on `form.priv.h` for `FIELDTYPE`, `_HAS_CHOICE`, and ETI return macros. Actual use of the callbacks happens in form-driver logic outside this subset.

## Integration Points
Choice-enabled field types can support `REQ_NEXT_CHOICE` and `REQ_PREV_CHOICE` requests elsewhere in the form library. This is the low-level counterpart to the C++ `cmCursesOptionsWidget`, though the listed UI code does not route through form-driver choice requests.

## Risks
The API offers no validation that the callbacks match field-type semantics, only that they exist. Misregistered choice functions can create confusing driver behavior that surfaces far from the registration site.

## Test/Build Signals
Runtime tests would need a custom field type exercised through the form driver’s choice requests. Build validation only confirms the callback-registration surface exists.
