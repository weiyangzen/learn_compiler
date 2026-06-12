# Research: sources/gcc/libgcc/config/alpha/vms-dwarf2eh.S

## Purpose
This assembly fragment forces the `.eh_frame` section to be individually loaded by the VMS linker so the unwinder can read it.

## Important APIs/Data Structures
There are no callable APIs. The file simply emits `.section .eh_frame,NOWRT` with alignment.

## Control Flow
No runtime flow exists; the effect is purely on link layout.

## Dependencies
It depends on VMS linker behavior for `NOWRT` sections and on the unwinder expecting `.eh_frame` to be reachable in the final image.

## Integration Points
This is the EH analogue of `vms-dwarf2.S`, ensuring unwind metadata is laid out usefully for libgcc’s unwinder on VMS.

## Risks
The file is narrowly scoped to a specific linker quirk, so its value disappears if toolchain behavior changes.

## Test/Build Signals
The practical signal is successful exception unwinding on VMS images whose `.eh_frame` would otherwise not be individually loaded.
