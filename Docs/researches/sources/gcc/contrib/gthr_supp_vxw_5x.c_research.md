# Research: sources/gcc/contrib/gthr_supp_vxw_5x.c

## Purpose
This C source is a VxWorks 5.x kernel-side support module for GCC’s gthread runtime. It supplies thread-specific data storage hooks and destructor-context entry points expected by GCC’s VxWorks threading support.

## Important APIs/data structures
It exports four functions: `__gthread_get_tsd_data`, `__gthread_set_tsd_data`, `__gthread_enter_tsd_dtor_context`, and `__gthread_leave_tsd_dtor_context`. The central data structure is VxWorks’ `WIND_TCB`, with one integer field chosen as `TSD_SLOT` via `#define TSD_SLOT reserved1`.

## Control flow
There is no complex flow. The getter casts `tcb->TSD_SLOT` to `void *`; the setter casts a pointer back to `int` and stores it; the destructor-context functions are intentional no-ops for VxWorks 5.x. A small `UNUSED` macro hides unused-parameter warnings.

## Dependencies
Depends on VxWorks headers `vxWorks.h` and `taskLib.h`, the `WIND_TCB` layout, and GCC’s gthread runtime expecting these exact symbol names.

## Integration points
The file is meant to be copied into VxWorks build trees and referenced from Tornado or command-line kernel configuration files, not compiled as part of GCC itself.

## Risks
The file explicitly is not 64-bit clean because it stores pointers in `int`. It also assumes the selected TCB slot is unused by other kernel components. Those are platform constraints rather than incidental bugs.

## Test/build signals
Build signals are external: successful VxWorks kernel rebuild and functioning C++/gthread support. The source comments document the expected integration procedure.
