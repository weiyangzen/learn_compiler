# Research: sources/gcc/gcc/fortran/data.h

## Purpose
`data.h` declares the public helpers used by the Fortran front end to resolve and finalize DATA statement initialization.

## Important APIs and Data Structures
- `gfc_formalize_init_value(gfc_symbol *)` normalizes a symbol initializer after DATA processing.
- `gfc_get_section_index(gfc_array_ref *, mpz_t *, mpz_t *, int *)` initializes array-section iteration state and computes the first offset.
- `gfc_assign_data_value(gfc_expr *, gfc_expr *, mpz_t, mpz_t *)` applies one DATA initializer, optionally repeated, to a symbol/subobject.
- `gfc_advance_section(mpz_t *, gfc_array_ref *, mpz_t *, int *)` advances section iteration and recomputes the offset.
- The declarations expose `gfc_symbol`, `gfc_array_ref`, `gfc_expr`, and GMP `mpz_t`-based offset state.

## Control Flow
The header has no executable flow. The intended DATA flow is: initialize section state with `gfc_get_section_index`, repeatedly call `gfc_assign_data_value`, advance section offsets with `gfc_advance_section` where needed, then call `gfc_formalize_init_value` after all DATA statements for a symbol have been processed.

## Dependencies
The header assumes the including translation unit has declarations for Fortran front-end structures and GMP `mpz_t`. Implementation details live in `data.cc` and use the constructor API, expression simplification, diagnostics, and type conversion.

## Integration Points
`data.h` is the interface between DATA statement resolution code and the initializer-construction implementation. It keeps DATA-specific constructor and section mechanics out of callers such as the resolver.

## Risks
- Callers own correct initialization and clearing of `mpz_t` arrays passed into section helpers.
- The `repeat` pointer in `gfc_assign_data_value` has semantic constraints: it is only valid for full-array repeated initialization, not arbitrary sections.
- Header declarations do not encode ownership of lvalue/rvalue expressions, so callers must follow implementation conventions.

## Test and Build Signals
Build signals are signature consistency with `data.cc` and callers. Behavioral signals come from DATA resolver tests that cover scalar, array, section, repeated, and structure initializers using this four-function interface.
