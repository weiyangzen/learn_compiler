# Research: sources/cmake/Source/CursesDialog/form/fty_regex.c

## Purpose
`fty_regex.c` defines a regular-expression-backed field type. It compiles a regex at type-construction time, shares that compiled object across copies with reference counting, and validates field contents by executing the regex.

## Important APIs/Data Structures
- POSIX branch payload: `RegExp_Arg { regex_t *pRegExp; unsigned long *refCount; }`.
- Legacy branch payload: `RegExp_Arg { char *compiled_expression; unsigned long *refCount; }`.
- Lifecycle callbacks: `Make_RegularExpression_Type`, `Copy_RegularExpression_Type`, `Free_RegularExpression_Type`.
- Validation callback: `Check_RegularExpression_Field`.
- Exported type pointer: `TYPE_REGEXP`.

## Control Flow
- Build-time feature macros choose between POSIX `<regex.h>`, older `<regexp.h>` / `<regexpr.h>`, or a no-regex fallback.
- `Make_RegularExpression_Type` compiles the pattern, allocates a shared reference counter, and returns `NULL` on compilation failure.
- `Copy_RegularExpression_Type` does not deep-copy the compiled regex; it increments `refCount` and returns the same compiled object.
- `Free_RegularExpression_Type` decrements `refCount` and frees the compiled representation when the last reference is released.
- `Check_RegularExpression_Field` runs `regexec` or `step` against `field_buffer(field,0)`.

## Dependencies
- Includes `form.priv.h` plus one of the regex headers depending on feature macros.
- Uses `malloc`, `free`, POSIX regex APIs or historical compile/step APIs, and `field_buffer`.

## Integration Points
- Consumed by `frm_driver.c` only at field-validation time; there is no per-character checker here.
- Applications install the type through `TYPE_REGEXP` with a pattern string argument.

## Risks
- The POSIX cleanup path calls `regfree(ap->pRegExp)` but never frees the heap-allocated `regex_t` object itself, so the compiled wrapper appears to leak.
- Several preprocessor tests use bitwise `|` rather than logical `||`; this still works for integer feature macros but is less clear and more brittle.
- If no regex backend is available, construction always returns `0`, making the type unusable at runtime.

## Test/Build Signals
- High build sensitivity to regex feature macros and header availability.
- Good checks include compile failure handling, shared-reference copy/free behavior, and validation under both POSIX and legacy regex configurations.
