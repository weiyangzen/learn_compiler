# Research: sources/cmake/Source/CursesDialog/form/frm_user.c

## Purpose
`frm_user.c` implements the opaque user pointer attached to every form. It is a storage convenience for applications and is not interpreted by the form library itself.

## Important APIs/Data Structures
- Exported APIs: `set_form_userptr`, `form_userptr`.
- Reads/writes `FORM::usrptr`.

## Control Flow
- `set_form_userptr` normalizes the form, assigns the pointer, and returns `E_OK`.
- `form_userptr` normalizes the form and returns the stored pointer, or `NULL` if none was assigned.

## Dependencies
- Includes `form.priv.h`.
- Uses `Normalize_Form` and `RETURN`.

## Integration Points
- Hook callbacks or application code can use this slot to associate domain state with a `FORM *`.
- The rest of the form subsystem does not consume `usrptr`.

## Risks
- No lifetime management: the library stores the pointer verbatim and never copies or frees it.
- No posted-state guard, so applications can swap associated state while the form is active.

## Test/Build Signals
- Minimal code path.
- Useful checks are pointer round-trip behavior and whether normalization preserves a predictable default object for `NULL` input.
