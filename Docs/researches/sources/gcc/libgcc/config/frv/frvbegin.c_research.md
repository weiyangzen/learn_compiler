# Research: sources/gcc/libgcc/config/frv/frvbegin.c

## Purpose
This file is the FR-V startup-side CRT support module. It emits section sentinels, registers exception frames, and drives constructor/destructor execution and `__main` initialization behavior.

## Important APIs/Data Structures
- Emits sentinel objects for `__CTOR_LIST__`, `__DTOR_LIST__`, `__EH_FRAME_BEGIN__`, and optionally `__ROFIXUP_LIST__`.
- Exports `__frv_register_eh`, `__frv_deregister_eh`, `__do_global_dtors`, `__do_global_ctors`, and `__main`.
- Uses `func_ptr` arrays from `gbl-ctors.h` and the generic unwind frame registration APIs.

## Control Flow
- Constructor and destructor section sentinels are defined at file scope with inline assembly.
- `__frv_register_eh`/`__frv_deregister_eh` register and unregister `.eh_frame` data with libgcc's frame registry.
- `__do_global_ctors` walks constructor lists in reverse order and arranges destructor execution via `atexit`.
- `__main` guards constructor execution so it runs only once even if `main` is re-entered recursively.

## Dependencies
- Includes `../libgcc/unwind-dw2-fde.h` and `gbl-ctors.h`.
- Depends on optional FDPIC behavior for `.rofixup`.

## Integration Points
- Linked early in FR-V binaries to establish ctor/dtor and EH section boundaries.
- Complemented by `frvend.c`, which emits the end sentinels.

## Risks
- Constructor list traversal must match linker-produced sentinel format exactly.
- EH registration order matters; if omitted or duplicated, exception handling degrades badly.

## Test/Build Signals
- Startup, destructor, and exception-registration tests are the main validation.
