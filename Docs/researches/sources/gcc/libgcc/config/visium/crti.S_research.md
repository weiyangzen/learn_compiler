# Research: sources/gcc/libgcc/config/visium/crti.S

## Purpose
This file starts the Visium `.init` and `.fini` sections. It creates the stack/register setup that later initialization or finalization code is linked into.

## Important APIs/Data Structures
The exported symbols are `__init` in `.init` and `__fini` in `.fini`. There are no explicit data structures; the important state is the stack frame built from `r23`, `r22`, and `r21`.

## Control Flow
`__init` and `__fini` have identical bodies. Each subtracts eight bytes from `r23`, stores `r22` and `r21` into the new frame, and then copies `r22` into `r23`, effectively establishing the frame shape expected by the corresponding epilogue in `crtn.S`.

## Dependencies
It depends on the Visium assembler and ABI register conventions, especially the meaning of `r23`, `r22`, and `r21` in startup code. It also depends on the linker concatenating `.init` and `.fini` fragments in the usual crt order.

## Integration Points
`crti.S` is linked before user or runtime `.init`/`.fini` fragments, so its prologue brackets later constructor/destructor code. It is paired directly with `sources/gcc/libgcc/config/visium/crtn.S`, which closes the frame and returns.

## Risks
The implementation is intentionally minimal, so any ABI mismatch in the chosen registers would break every constructor/destructor path. Because the file is only the opening half of the sequence, it is also fragile with respect to link ordering.

## Test/Build Signals
The explicit `.file`, `.ident`, section declarations, and symbol exports are the main build signals. There are no local tests; correct behavior is inferred from successful constructor/destructor execution on Visium binaries.
