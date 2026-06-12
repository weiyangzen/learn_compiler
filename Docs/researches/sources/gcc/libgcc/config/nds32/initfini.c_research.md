# Research: sources/gcc/libgcc/config/nds32/initfini.c

## Purpose
This source manages NDS32 constructor and destructor lists, `.init` and `.fini` section bracketing, and optional DWARF2 unwind-frame registration. It is the central C-side startup/finalization glue for the target.

## Important APIs/Data Structures
Important routines include __nds32_register_eh, __nds32_deregister_eh, __do_global_dtors, __do_global_ctors. The file defines static `__CTOR_LIST__`, `__DTOR_LIST__`, `__CTOR_END__`, `__DTOR_END__`, optional `__EH_FRAME_BEGIN__` and `__EH_FRAME_END__`, and uses `struct object` from {fmt(incs)} for unwind registration.

## Control Flow
At startup, linked `.init` code eventually calls `__do_global_ctors` in reverse order. At shutdown, `.fini` enters `__do_global_dtors`, which walks destructor pointers forward. When unwind support is enabled, constructor/destructor-attributed helper functions register and deregister `.eh_frame` data using `__register_frame_info` and `__deregister_frame_info`.

## Dependencies
It depends on crt link ordering, section concatenation, optional DWARF2 unwind support, and linker-visible constructor and destructor arrays.

## Integration Points
This file is the target-specific bridge between libgcc's unwind runtime, GCC's constructor machinery, and the NDS32 crt entry and exit objects.

## Risks
Constructor/destructor ordering and unwind registration are notoriously order-sensitive. A mismatch between section layout and the iteration logic would only surface during process startup, shutdown, or exception handling.

## Test/Build Signals
The build signal is successful assembly or compilation of the NDS32 runtime objects with the expected configuration macros. Runtime confidence comes from booting or simulating the matching vector-size and nesting configuration and observing correct ISR dispatch, state save/restore, and startup handoff.
