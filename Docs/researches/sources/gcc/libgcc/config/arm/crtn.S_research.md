# Research: sources/gcc/libgcc/config/arm/crtn.S

## Purpose
Defines the epilogue portion of ARM `_init` and `_fini` section entry points. It closes the stack frame opened by `crti.S` and returns control to the caller.

## Important APIs/Data Structures
Defines the `FUNC_END` macro and emits EABI attributes analogous to `crti.S`. The only meaningful implicit structure is the stack frame layout created by the matching prologue.

## Control Flow
The file contributes the final instructions in `.init` and `.fini`: restore saved registers and branch back through `lr` using either `bx lr` or `mov pc, lr` depending on Thumb interworking requirements. Thumb and ARM modes have different restore sequences but serve the same pairing role with `crti.S`.

## Dependencies
Depends on the prologue shape defined in `crti.S`, on `__thumb__`/`__THUMB_INTERWORK__`, and on the linker placing this object last in `.init`/`.fini` composition. It is one half of a tightly coupled startup-object pair.

## Integration Points
Linked after all other `.init`/`.fini` contributors so that it seals the frame and guarantees a return from those sections. It supports global constructor/destructor and user `.init`/`.fini` logic on ARM targets.

## Risks
Any mismatch with `crti.S` will corrupt stack or register restoration. Because the file is intentionally tiny and link-order dependent, such problems can be difficult to diagnose from source alone.

## Test/Build Signals
Proper execution and return from `_init`/`_fini` across ARM and Thumb builds is the key runtime signal. Stack alignment and preserved-register validation should be part of startup-object testing.
