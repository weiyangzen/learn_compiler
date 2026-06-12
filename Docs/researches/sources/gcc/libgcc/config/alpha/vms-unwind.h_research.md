# Research: sources/gcc/libgcc/config/alpha/vms-unwind.h

## Purpose
This header implements Alpha/VMS fallback unwinding for frames that lack DWARF FDEs, especially VMS exception dispatcher and condition-handler frames.

## Important APIs/Data Structures
It defines `MD_FALLBACK_FRAME_STATE_FOR` as `alpha_vms_fallback_frame_state`. Important concepts are procedure values (`PV`), VMS procedure descriptor kinds `PDSC$K_KIND_FP_STACK` and `PDSC$K_KIND_FP_REGISTER`, VMS invocation-context blocks, and condition-handler structures like `CHFCTX`, `CHF$SIGNAL_ARRAY`, and `CHF$MECH_ARRAY`.

## Control Flow
The fallback handler identifies the current procedure descriptor from the saved frame pointer, determines whether the frame is a normal stack/register frame or the VMS exception dispatcher, computes the caller CFA accordingly, and records saved-register locations based on procedure-descriptor metadata. If unwinding across the system exception dispatcher, it additionally queries VMS invocation context services to locate the signaling frame, remaps the return-address column to the condition PC, and harvests extra saved registers from CHF mechargs and REI frame state.

## Dependencies
It depends heavily on VMS headers, runtime services like `LIB$GET_INVO_CONTEXT`, and exact Alpha/VMS ABI conventions for procedure descriptors and exception dispatch.

## Integration Points
This is the OS-specific emergency path for libgcc unwinding on Alpha/VMS when normal DWARF metadata is unavailable. It complements `vms-dwarf2eh.S` and `vms-gcc_shell_handler.c`.

## Risks
The code is deeply ABI-bound and mixes debugger-style frame reconstruction with live OS service calls. Errors here can make exception propagation across VMS system frames impossible.

## Test/Build Signals
Strong signals are successful propagation through condition handlers and system exception frames, correct CFA reconstruction, and correct saved-register recovery for both stack-frame and register-frame procedures.
