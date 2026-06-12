# Research: sources/cmake/Source/CursesDialog/form/fld_info.c

## Purpose
Provides read-only accessors for field construction parameters and current dynamic sizing state. It lets callers inspect both the original geometry and the mutable dynamic dimensions of a field.

## Important APIs/Data Structures
`field_info(...)` returns `rows`, `cols`, `frow`, `fcol`, `nrow`, and `nbuf`. `dynamic_field_info(...)` returns `drows`, `dcols`, and `maxgrow`.

## Control Flow
Each function validates the field pointer, conditionally fills any non-null out-parameters, and returns `E_OK` or `E_BAD_ARGUMENT`. There are no side effects on field or form state.

## Dependencies
Depends on `form.priv.h` and the `FIELD` structure layout. The values exposed here are maintained by constructors and by dynamic growth logic elsewhere in the form library.

## Integration Points
These accessors are public form-library APIs and useful for diagnostic or layout-aware callers. The listed C++ UI code does not call them directly but depends indirectly on the geometry semantics they expose.

## Risks
Because the functions merely expose stored state, the main risk is callers treating `drows`/`dcols` as authoritative without understanding delayed synchronization or dynamic-field growth rules elsewhere.

## Test/Build Signals
Runtime tests should compare returned values against known field construction parameters and any dynamic growth scenarios. Build validation is trivial because the file is purely accessor logic.
