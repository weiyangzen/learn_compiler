# Research: sources/gcc/libgcc/config/xtensa/crti.S

## Purpose
This file starts the Xtensa `.init` and `.fini` sections by creating the stack frame that later section fragments will run inside.

## Important APIs/Data Structures
The visible entry points are `_init` and `_fini`. The critical implicit structure is the stack frame shape, which differs between the windowed ABI (`entry sp, 64`) and the CALL0 ABI (manual stack allocation plus saved `a0`).

## Control Flow
The file emits one body for `_init` and one for `_fini`. Each checks the ABI at assembly time and either enters a 64-byte frame for windowed Xtensa or subtracts 32 bytes from `sp` and stores `a0` at the base of the frame for CALL0.

## Dependencies
It depends on `xtensa-config-builtin.h`, Xtensa ABI feature macros, and linker concatenation of `.init`/`.fini` fragments. On Linux/ELF it also emits `.note.GNU-stack` to mark the stack non-executable.

## Integration Points
`crti.S` is linked before user or runtime initialization code and is paired with `sources/gcc/libgcc/config/xtensa/crtn.S`, which supplies the return sequence. Together they bracket all `.init` and `.fini` payloads for Xtensa executables and shared objects.

## Risks
The file assumes the ABI-selected frame layout exactly matches what `crtn.S` will tear down. A mismatch between windowed vs CALL0 expectations would break all constructor/destructor execution on Xtensa.

## Test/Build Signals
The main signals are the explicit ABI split and the emitted non-executable-stack note on Linux. There are no local tests; successful startup/shutdown execution is the practical validation path.
