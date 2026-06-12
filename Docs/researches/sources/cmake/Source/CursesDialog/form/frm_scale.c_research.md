# Research: sources/cmake/Source/CursesDialog/form/frm_scale.c

## Purpose
`frm_scale.c` exposes a read-only query for overall form geometry. It is a small API wrapper around cached dimensions stored in `FORM`.

## Important APIs/Data Structures
- Exported API: `scale_form`.
- Reads `FORM::rows`, `FORM::cols`, and `FORM::field`.

## Control Flow
- Rejects `NULL` forms with `E_BAD_ARGUMENT`.
- Rejects forms without connected fields with `E_NOT_CONNECTED`.
- Writes row/column outputs only when the caller provided non-`NULL` pointers.
- Returns `E_OK` on success.

## Dependencies
- Includes `form.priv.h`.
- Uses `RETURN`.

## Integration Points
- The dimensions reported here are consumed by callers sizing windows before `post_form`.
- `post_form` separately checks these cached dimensions against the actual target subwindow size.

## Risks
- This file trusts that `form->rows` and `form->cols` were computed correctly when fields were attached; it does no recomputation.

## Test/Build Signals
- Very low complexity.
- Practical regression checks are null handling, unconnected form handling, and consistency with `post_form` window-fit checks.
