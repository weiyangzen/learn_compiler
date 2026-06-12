# Research: sources/gcc/libgcc/config/arc/crttls.S

## Purpose
This file provides ARC/newlib TLS glue, including a `__read_tp` helper and static initialization of the thread pointer register for the main thread control block.

## Important APIs/Data Structures
The key API is `__read_tp`, which returns the current TLS register value. Important data objects are the `.tbss` symbols `__main_tcb` and `__main_tcb_end`, and the compile-time selector `__ARC_TLS_REGNO__`.

## Control Flow
When TLS is enabled (`__ARC_TLS_REGNO__ != -1`), the file defines `__read_tp` to move the hardware TLS register into `r0` and return. It also emits `.init` code that seeds the TLS register with `__main_tcb_end + 256`.

## Dependencies
It depends on ARC assembler preprocessing, newlib TLS expectations, and the target defining a usable TLS register number.

## Integration Points
This is startup/runtime glue for ARC TLS support, providing both early initialization and the read helper expected by higher-level runtime code.

## Risks
The static main-TCB placement and fixed `+256` offset are ABI assumptions. If `__ARC_TLS_REGNO__` is wrong or unsupported, the whole file is effectively disabled.

## Test/Build Signals
Good signals are correct `__read_tp` behavior and functioning thread-local storage on ARC/newlib targets that enable TLS.
