# Research: sources/gcc/libgcc/config/mmix/crtn.S

## Purpose
This file closes MMIX startup support by allocating the final global registers and finishing the `_init` and `_fini` section fragments. It is intended to be the last crt object on the link line.

## Important APIs/Data Structures
It defines architectural global-register aliases such as `sp`, `fp`, static-chain storage, exception-state registers, and, for the GNU ABI, a bank of parameter registers. It also contributes to sections .init, .fini.

## Control Flow
The executable logic is minimal. The `.init` and `.fini` endings synthesize a return address in `rJ`, `POP` back through the register stack, restore the previous `rJ`, and `POP` again to return to the original caller.

## Dependencies
It depends on MMIX register-stack semantics and on link-order discipline so its register allocations and crt fragments are truly last.

## Integration Points
Linked with `crti.S`, this file ensures the MMIX runtime has both startup entry and orderly return from constructor and finalizer sections.

## Risks
The main risk is link-order sensitivity. Because the file intentionally claims top-of-range global registers and terminates `_init` and `_fini`, moving it earlier changes ABI-visible resource allocation.

## Test/Build Signals
These files mostly validate through successful link composition of the MMIX runtime image. A simple execution path from simulator entry through `_init`, `main`, and termination is the key runtime signal.
