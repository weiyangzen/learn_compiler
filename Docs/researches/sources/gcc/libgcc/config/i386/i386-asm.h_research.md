# Research: sources/gcc/libgcc/config/i386/i386-asm.h

## Purpose
Provides shared assembly macros for x86 libgcc stubs, covering CFI annotations, symbol decoration, hidden/global function boilerplate, and the SSE/AVX save-restore sequences reused by cross-ABI bridge helpers.

## Important APIs/Data Structures
- CFI macros collapse either to real assembler directives or no-ops depending on capability.
- Function macros normalize ELF symbol metadata and user-label prefixes.
- `SSE_SAVE` and `SSE_RESTORE` encode the shared XMM save/restore sequences, with AVX byte fallbacks where needed.

## Control Flow
The header is purely declarative at assemble time: callers define mode-selection macros, include the header, and expand its helper macros while emitting assembly functions.

## Dependencies
Depends on `auto-target.h`, assembler CFI support, and consistent coordination with the save/restore headers that consume its macros.

## Integration Points
It is shared infrastructure for Windows stack-probe code and MS/System V ABI bridge stubs.

## Risks
A mistake here fans out to many assembly files, and the raw-byte AVX fallbacks are especially hard to modify safely.

## Test/Build Signals
Build signal is successful assembly of every consumer under both AVX-aware and older assemblers. Runtime signal is preserved unwind metadata and correct nonvolatile-register save/restore behavior.
