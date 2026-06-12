# Research: sources/gcc/libgcc/config/unwind-dw2-fde-darwin.c

## Purpose
This file adapts libgcc's DWARF2 FDE lookup to Darwin's process-wide KeyMgr model. Its job is to find `.eh_frame` data for Mach-O images that may not have been registered yet and make those frames visible to the unwinder.

## Important APIs/Data Structures
`_Unwind_Find_FDE` is the exported entry point. `live_image_destructor` tears down image-specific unwind state, and `examine_objects` scans KeyMgr's live-image list for new `.eh_frame` sections. `struct km_object_info` stores the `seen_objects` and `unseen_objects` lists that libgcc's generic `unwind-dw2-fde.c` expects, while `struct live_images` mirrors Darwin's loaded-image metadata plus per-image unwind bookkeeping such as `examined_p`, `fde`, and `object_info`.

## Control Flow
The file first redirects the generic implementation by redefining `_Unwind_Find_FDE` to `_Unwind_Find_registered_FDE` and including `unwind-dw2-fde.c`; that gives it the normal search over already-registered objects. The real `_Unwind_Find_FDE` then acquires `KEYMGR_GCC3_DW2_OBJ_LIST`, restores `seen_objects` and `unseen_objects`, tries the registered-object search, and if that fails calls `examine_objects`.

`examine_objects` walks `KEYMGR_GCC3_LIVE_IMAGE_LIST`, skips images already marked with `EXAMINED_IMAGE_MASK`, locates `__eh_frame` in `__DATA` for PowerPC or `__TEXT` otherwise, and constructs a temporary or heap-allocated `struct object` describing that FDE range. It uses `search_object` to test whether the target PC falls inside the image, optionally promotes the object into the global `seen_objects` list, and computes `bases->tbase`, `bases->dbase`, and `bases->func` from the FDE encoding if a match is found.

## Dependencies
It depends on GCC unwind internals from `dwarf2.h`, `unwind.h`, `unwind-pe.h`, `unwind-dw2-fde.h`, and the included `unwind-dw2-fde.c`. Darwin-specific dependencies are the KeyMgr APIs `_keymgr_get_and_lock_processwide_ptr`, `_keymgr_set_and_unlock_processwide_ptr`, `_keymgr_unlock_processwide_ptr`, plus Mach-O section queries via `getsectdatafromheader` and `getsectdatafromheader_64`.

## Integration Points
This code sits directly on the unwinder hot path for Darwin targets using DWARF2 exceptions. It integrates with the generic FDE search logic by preserving the global `seen_objects`/`unseen_objects` contract, and with Darwin's image loader by consuming the live-image list and installing `live_image_destructor` callbacks for later unload cleanup.

## Risks
Allocation failure changes behavior: the code falls back to a temporary `panicob`, allowing a one-off search but preventing caching of the image. The design is also sensitive to Mach-O segment placement (`__DATA` vs `__TEXT`), target word size (`__LP64__`), and image-lifetime ordering because destructors may run while the live-image list is still active.

## Test/Build Signals
The file is heavily guarded by target assumptions rather than local tests. Strong build signals are the explicit Darwin/Mach-O interfaces, the deliberate avoidance of `gthr.h`, and the compile-time split between 32-bit and 64-bit header readers.
