# Research: sources/gcc/libgcc/config/arc/linux-unwind-reg.def

## Purpose
Defines the canonical ARC Linux signal-frame register save order used by the ARC unwind support. It is a data-definition fragment intended for multiple inclusion under different `REGISTER_IN_STACK` macro definitions.

## Important APIs/Data Structures
Contains a flat ordered list of `REGISTER_IN_STACK(REG_NAME, ID)` entries for scratch registers, frame/global pointers, blink, stack pointer, and pseudo-register slots like `bta`, `lp_start`, and `ret`. The data structure is effectively a declarative register-order table.

## Control Flow
There is no executable control flow; the file is consumed textually to build either an enum of stack-order indices or an array of DWARF register IDs. The order matters because it must match the Linux kernel signal-frame layout.

## Dependencies
Consumed by `linux-unwind.h` under different macro meanings. It depends on the kernel-maintained register save layout staying synchronized with the order encoded here.

## Integration Points
This file is the shared source of truth for ARC signal-frame unwind register ordering. `linux-unwind.h` includes it to build both symbolic indices and `register_id_for_index`.

## Risks
Any mismatch with the kernel's actual `sigcontext` layout will break unwinding across signal frames. Because it is a macro fragment rather than standalone code, accidental edits can be hard to validate in isolation.

## Test/Build Signals
The strongest signal is successful unwinding across ARC Linux signal handlers. Build-time consumers should produce consistent enum and array sizes, and runtime unwind tests should verify restored register mapping from real signal frames.
