# Research: sources/gcc/libgcc/vtv_start.c

## Purpose
This file defines the start boundary of the vtable verification section and re-enables writes to that section early in startup. It is the “opening bracket” matched by `vtv_end.c`.

## Important APIs/Data Structures
- Constructor `__VLTunprotect` runs at priority `98`.
- `_vtable_map_vars_start` is an aligned, protected-visibility symbol placed first in `.vtable_map_vars`.
- Uses `__VLTChangePermission(__VLTP_READ_WRITE)`.

## Control Flow
- Very early during constructor processing, `__VLTunprotect` flips the vtable-map pages to read-write so the verification runtime can populate them.
- The empty aligned `_vtable_map_vars_start` symbol forces the section to begin on a page boundary.

## Dependencies
- Depends on `vtv-change-permission.h` for page size and permission-change routines.
- Assumes the driver injects `vtv_start.o` immediately after `crtbegin.o`.

## Integration Points
- Pairs with `vtv_end.c` to isolate `.vtable_map_vars` onto dedicated pages.
- Used only with GCC’s `-fvtable.verify` support.

## Risks
- Startup correctness depends on constructor priority ordering relative to later permission-hardening and any runtime initialization that writes section contents.
- Linker placement is part of the design contract; if the object moves, the page boundary assumption weakens.

## Test/Build Signals
- Good signals are linked-binary section alignment and successful runtime write access before the section is sealed read-only.
