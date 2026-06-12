# Research: sources/cmake/Source/CursesDialog/form/fty_enum.c

## Purpose
`fty_enum.c` implements an enumerated-choice field type. It validates a field against a keyword list and also supports `REQ_NEXT_CHOICE` / `REQ_PREV_CHOICE` cycling.

## Important APIs/Data Structures
- Private payload: `enumARG { char **kwds; int count; bool checkcase; bool checkunique; }`.
- Lifecycle callbacks: `Make_Enum_Type`, `Copy_Enum_Type`, `Free_Enum_Type`.
- Matching helpers: `Compare`, `SKIP_SPACE`, `NOMATCH`, `PARTIAL`, `EXACT`.
- Validation/cycling callbacks: `Check_Enum_Field`, `Next_Enum`, `Previous_Enum`.
- Exported type pointer: `TYPE_ENUM`.

## Control Flow
- `Make_Enum_Type` stores the keyword array pointer, normalizes boolean flags from varargs, and precomputes the keyword count.
- `Compare` trims leading spaces and returns exact, partial, or no match, optionally case-insensitively.
- `Check_Enum_Field` scans keywords until it finds a match. If uniqueness is required and the first match is only partial, it continues looking for either an exact match or ambiguity. On success it canonicalizes the buffer via `set_field_buffer(field, 0, matched_keyword)`.
- `Next_Enum` and `Previous_Enum` locate the current exact match and wrap through the keyword array to load the adjacent value.

## Dependencies
- Includes `form.priv.h`.
- Uses `field_buffer`, `set_field_buffer`, `toupper`, `malloc`, and the choice hooks in `FIELDTYPE`.

## Integration Points
- `frm_driver.c` consumes `next`/`prev` through `Next_Choice` and `Previous_Choice`, and field validation through `Check_Field`.
- Canonicalization is delegated back into `set_field_buffer`, so enum validation participates in the same screen/buffer synchronization path as application writes.

## Risks
- The type stores the keyword array pointer without copying the strings, so the caller must keep that storage alive.
- Validation has side effects: successful checks rewrite the field buffer to the canonical keyword spelling.
- Partial-match uniqueness rules are subtle and can change user-visible behavior depending on keyword ordering.

## Test/Build Signals
- Good checks include case-sensitive versus case-insensitive matching, ambiguous partial matches, canonical buffer rewriting, and next/previous wraparound.
