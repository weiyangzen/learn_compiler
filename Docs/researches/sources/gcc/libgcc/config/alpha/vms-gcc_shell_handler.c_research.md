# Research: sources/gcc/libgcc/config/alpha/vms-gcc_shell_handler.c

## Purpose
This file implements `__gcc_shell_handler`, a static VMS condition-handler wrapper that dispatches to the user handler currently installed by GCC-generated code.

## Important APIs/Data Structures
The exported API is `__gcc_shell_handler(struct chf$signal_array *, struct chf$mech_array *)`. Important helpers are `PV_FOR(FP)` for deriving a procedure descriptor from a frame pointer and `get_dyn_handler_pointer`, which decodes handler metadata from VMS procedure descriptors.

## Control Flow
`get_dyn_handler_pointer` inspects the procedure descriptor kind, selects the appropriate `handler_data` field offset, reads the frame-relative slot that holds the live handler address, and returns it. `__gcc_shell_handler` then either returns `SS$_RESIGNAL` when no handler is installed or tail-dispatches logically by calling the resolved user handler with the original VMS condition arguments.

## Dependencies
It depends on VMS condition-handling headers such as `<vms/chfdef.h>` and procedure-descriptor definitions from `<vms/pdscdef.h>`.

## Integration Points
GCC uses this wrapper around dynamically established VMS condition handlers so the static condition-vector entry can remain stable while the actual user handler changes at runtime.

## Risks
The code hardcodes descriptor-layout offsets for specific procedure kinds. Unsupported descriptor kinds fall through to “no handler”, so ABI drift or unhandled kinds would cause unexpected resignal behavior.

## Test/Build Signals
Useful signals are successful invocation of an installed VMS condition handler through the shell wrapper and correct fallback to `SS$_RESIGNAL` when no dynamic handler is present.
