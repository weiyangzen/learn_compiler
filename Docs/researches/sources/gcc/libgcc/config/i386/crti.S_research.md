# Research: sources/gcc/libgcc/config/i386/crti.S

## Purpose
Starts the x86 `.init` and `.fini` functions used by startup and teardown code. It is the opening crt fragment paired with `crtn.S`.

## Important APIs/Data Structures
- Global labels `_init` and `_fini` mark the start of the composite section functions.
- ELF type metadata identifies them as functions.

## Control Flow
The file simply switches into `.init` and `.fini` and emits the opening labels. Later objects can contribute code before `crtn.S` closes the functions.

## Dependencies
Depends on ELF section semantics and GCC startfile ordering.

## Integration Points
This is part of the x86 crt chain linked before `crtbegin.o` and any other object contributing init/fini section code.

## Risks
The file is tiny but entirely positional; linking it in the wrong place corrupts constructor/finalizer control flow.

## Test/Build Signals
Build signal is successful assembly and inclusion in the startfile list. Runtime signal is correct constructor/finalizer dispatch.
