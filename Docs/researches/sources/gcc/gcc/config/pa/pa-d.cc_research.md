# Research: sources/gcc/gcc/config/pa/pa-d.cc

## Purpose
This file implements the HPPA-specific target hooks used by GCC's D front end. It publishes D builtin version identifiers and structured target-info handlers for float ABI and object format queries.

## Important APIs/data structures
- `pa_d_target_versions()`: registers `HPPA64` or `HPPA`, plus `D_SoftFloat` or `D_HardFloat`.
- `pa_d_register_target_info()`: installs `d_target_info_spec` handlers.
- Static handlers: `pa_d_handle_target_float_abi()` returns `"soft"` or `"hard"`; `pa_d_handle_target_object_format()` returns `"som"` or `NULL_TREE`.

## Control flow
The front end calls `pa_d_target_versions` to seed D version conditions based on `TARGET_64BIT` and `TARGET_SOFT_FLOAT`. Separately, `pa_d_register_target_info` constructs a small handler table and passes it to `d_add_target_info_handlers`, allowing `__traits(getTargetInfo, ...)` queries to dispatch to the static helper functions.

## Dependencies
- Includes `tm_d.h`, `d/d-target.h`, and `d/d-target-def.h` for D target-hook integration.
- Relies on HPPA backend macros such as `TARGET_64BIT`, `TARGET_SOFT_FLOAT`, and `TARGET_SOM`.
- Uses generic tree-building helpers like `build_string_literal`.

## Integration points
- Declared by `pa-d.h`, which maps the D front-end hook macros to these functions.
- Bridges PA backend configuration into D language semantics without affecting C/C++ front ends.

## Risks
- `objectFormat` only reports `"som"` and otherwise returns null, so ELF or other formats deliberately provide no answer. Consumers must tolerate that absence.
- The file is small but front-end visible; wrong version strings would alter conditional compilation in D code.

## Test/build signals
- Build signal is straightforward compilation of the D front-end target glue.
- Functional checks would query D builtin versions and `__traits(getTargetInfo, "floatAbi")` / `"objectFormat"` on HPPA targets.
