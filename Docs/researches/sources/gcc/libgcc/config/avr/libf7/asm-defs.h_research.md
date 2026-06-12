# Research: sources/gcc/libgcc/config/avr/libf7/asm-defs.h

## Purpose
This header centralizes AVR-specific assembler and mixed C/assembly definitions used by LIBF7. It standardizes register names, function-definition macros, call/jump aliases, `movw` emulation, prologue/epilogue helper macros, and the flash-vs-RAM data-access policy seen by the rest of `libf7`.

## Important APIs/Data Structures
- Register and I/O definitions: `__tmp_reg__`, `__zero_reg__`, `__SREG__`, `__SP_L__`, `__SP_H__`.
- Assembly function macros: `DEFUN`, `ENDF`, `LABEL`.
- Call/jump abstraction: `XCALL`, `XJMP`, `XICALL`, `XIJMP`, `PC_SIZE`.
- Utility macros: `skipnext`, `wmov`.
- Stack-frame wrappers around AVR libgcc runtime helpers: `do_prologue_saves`, `do_epilogue_restores`.
- Data-placement policy macros: `RODATA_SECTION`, `USE_LD`, `USE_LPM`.

## Control Flow
The header branches first on `__AVR__` and then on `__ASSEMBLER__`, so some content is assembler-only while other definitions are shared with C. Within assembler mode it chooses instruction aliases based on AVR feature macros, conditionally synthesizes `wmov` if hardware `movw` is unavailable, and exposes macros that jump into libgcc’s common prologue/epilogue save-restore routines. At the end, generic logic selects either linear-address-space loads (`USE_LD`) or program-memory loads (`USE_LPM`) based on `__AVR_PM_BASE_ADDRESS__`.

## Dependencies
- AVR feature macros provided by the compiler: `__AVR_TINY__`, `__AVR_HAVE_MOVW__`, `__AVR_HAVE_JMP_CALL__`, `__AVR_HAVE_EIJMP_EICALL__`, `__AVR_HAVE_SPH__`, `__AVR_PM_BASE_ADDRESS__`.
- External dependency on AVR libgcc routines `__prologue_saves__` and `__epilogue_restores__`, documented inline by line-reference comments.
- Used from both assembly sources and C/C++ sources through `libf7.h`.

## Integration Points
- `libf7.h` includes this header, so its `USE_LD`/`USE_LPM` decision shapes constant storage and access throughout LIBF7.
- The assembler helper macros are intended for `libf7-asm.sx` and other AVR assembly in the same configuration subtree.
- The prologue/epilogue wrappers explicitly integrate with AVR `lib1funcs.S` helpers by name and offset.

## Risks
- It encodes low-level architectural assumptions; an incorrect feature macro produces valid assembly with wrong semantics.
- `wmov` emulation performs register-name decoding by macro iteration, which is powerful but fragile if naming conventions change.
- `USE_LD` versus `USE_LPM` affects constant placement and accessor semantics across the library, so misclassification would corrupt reads globally.
- The prologue/epilogue macros hardcode offset math into shared libgcc routines, making them sensitive to any upstream layout change there.

## Test/Build Signals
- Presence of both assembler-only and generic sections signals that this header is part of the core compile-time contract for LIBF7.
- The documented references to AVR `lib1funcs.S` confirm expected runtime integration.
- The `RODATA_SECTION` and `USE_LD`/`USE_LPM` macros are the clearest build-time signals for how constants are emitted and accessed on each AVR family.
