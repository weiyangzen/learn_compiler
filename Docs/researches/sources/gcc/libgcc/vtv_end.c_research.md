# Research: sources/gcc/libgcc/vtv_end.c

## Purpose
This file contributes the terminating symbol and post-construction permission hardening for GCC’s vtable verification runtime section. It marks the end of `.vtable_map_vars` and flips the section back to read-only after startup mutation is done.

## Important APIs/Data Structures
- Exports constructor `__VLTprotect`.
- Defines `_vtable_map_vars_end` as a page-sized object placed in `.vtable_map_vars`.
- Uses `__VLTChangePermission(__VLTP_READ_ONLY)` from `vtv-change-permission.h`.

## Control Flow
- During startup, constructor priority `100` runs `__VLTprotect`, which requests read-only permissions for the page-aligned vtable-map section.
- The global `_vtable_map_vars_end` object provides a page-sized zero-filled tail so no unrelated data shares the protected pages.

## Dependencies
- Depends entirely on `vtv-change-permission.h` for page size constants and permission toggling helpers.
- Assumes the driver/link order places this object near `crtend.o`, after user data added to the section.

## Integration Points
- Paired with `vtv_start.c`, which defines the aligned start symbol and temporarily unprotects the section earlier in initialization.
- Used only when programs are built with `-fvtable.verify`.

## Risks
- The design relies on exact link ordering and section placement; if those assumptions drift, unrelated data could become subject to `mprotect`.
- Constructor priority ordering must keep write-enabling and write-disabling in the intended order.

## Test/Build Signals
- Useful signals are correct section layout in linked binaries and successful runtime permission flips on platforms supporting the feature.
- This file is tiny, so link-order and startup-order tests matter more than unit-style logic tests.
