# Research: sources/gcc/libgcc/config/rs6000/darwin-crt2.c

## Purpose
Implements pre-Darwin-10.2 compatibility hooks that register and track loaded images for GCC unwind support via KeyMgr and dyld callbacks.

## Important APIs/data structures
- Exports `__darwin_gcc3_preregister_frame_info`.
- Defines `struct live_images` for per-image metadata and uses KeyMgr keys `301` and `302`.
- Declares dyld and KeyMgr entry points manually for cross-compilation friendliness.

## Control flow
- `darwin_unwind_dyld_add_image_hook` allocates and prepends a `live_images` node for a newly loaded image.
- `darwin_unwind_dyld_remove_image_hook` unlinks the matching node, sanity-checks its size, runs an optional destructor, and frees it.
- `__darwin_gcc3_preregister_frame_info` initializes KeyMgr, checks whether the system KeyMgr natively supports GCC3 entries, and if not, installs the add/remove hooks.

## Dependencies
- Includes `tconfig.h` and `tsystem.h`.
- Depends on Darwin KeyMgr and dyld callback conventions.

## Integration points
- Supports frame-registration tracking for older Darwin systems where the system runtime lacks native GCC3 unwind support.

## Risks
- This path is version-compatibility code; stale assumptions about KeyMgr or dyld behavior could break only on old systems and be hard to test.
- Manual linked-list manipulation occurs under processwide KeyMgr locks.

## Test/build signals
- Best validated on legacy Darwin/PowerPC environments by loading and unloading images while unwinding through GCC-generated frames.

