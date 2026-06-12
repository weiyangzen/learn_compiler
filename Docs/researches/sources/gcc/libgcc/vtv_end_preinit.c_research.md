# Research: sources/gcc/libgcc/vtv_end_preinit.c

## Purpose
This is the preinit-array variant of the vtable verification end marker. It performs the same end-of-section padding and read-only permission transition as `vtv_end.c`, but schedules the permission change through `.preinit_array` instead of a constructor.

## Important APIs/Data Structures
- Defines function `__VLTProtectPreinit`.
- Exports `_vtable_map_vars_end` in `.vtable_map_vars`.
- Publishes `__preinit_end` in `.preinit_array` pointing at `__VLTProtectPreinit`.

## Control Flow
- The loader executes `.preinit_array` functions before regular constructors.
- `__VLTProtectPreinit` calls `__VLTChangePermission(__VLTP_READ_ONLY)`.
- As in the constructor-based variant, the page-sized `_vtable_map_vars_end` object pads the protected section boundary.

## Dependencies
- Depends on `vtv-change-permission.h`.
- Relies on toolchain/linker support for `.preinit_array`.

## Integration Points
- Alternate startup model for the same vtable verification section management used by `vtv_start_preinit.c`.
- Selected when the runtime wants permission changes even earlier than constructor execution.

## Risks
- Preinit execution order is more constrained and platform-specific than ordinary constructors.
- The symbol name `__preinit_end` is another link-visible integration point that depends on section semantics remaining stable.

## Test/Build Signals
- Validation should confirm `.preinit_array` entries exist and execute before constructors.
- Section padding and permission toggling should mirror the behavior of the constructor-based variant.
