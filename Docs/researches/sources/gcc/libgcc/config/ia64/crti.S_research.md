# Research: sources/gcc/libgcc/config/ia64/crti.S

## Purpose
Provides the opening prologue fragments for IA-64 `.init` and `.fini` sections so later startup objects can insert code inside a well-formed stack frame.

## Important APIs/Data Structures
Exports `_init` and `_fini`, saves `ar.pfs` and `rp`, allocates a small frame, and records the caller stack pointer in `r35` for the matching epilogue emitted by `crtn.S`.

## Control Flow
Each section builds a standard IA-64 prologue: allocate a frame, preserve previous function state, save the return pointer, and establish the virtual frame. The actual constructor/destructor work is supplied by objects linked between `crti.S` and `crtn.S`.

## Dependencies
Depends on IA-64 assembler directives and the startup-link ordering convention that concatenates `.init` and `.fini` sections from multiple crt objects.

## Integration Points
This file is one endpoint of the IA-64 crt sandwich. `crtbegin.S`/`crtend.S` and user startup code rely on these prologues to execute inside a valid callable fragment.

## Risks
If the prologue shape stops matching `crtn.S`, the combined `_init`/`_fini` function will not restore state correctly.

## Test/Build Signals
Build signals are successful assembly into the target crt objects. Runtime signals are mostly indirect: `.init` and `.fini` fragments must execute and return cleanly.
