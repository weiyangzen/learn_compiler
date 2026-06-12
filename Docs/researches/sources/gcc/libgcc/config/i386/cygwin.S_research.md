# Research: sources/gcc/libgcc/config/i386/cygwin.S

## Purpose
Implements Windows stack-probing helpers such as `___chkstk`, `___chkstk_ms`, and `__alloca` for x86 and x86-64, ensuring guard pages are committed in page-sized steps during large stack growth.

## Important APIs/Data Structures
- Assembly entry points probe stack pages in 4 KiB increments.
- CFI macros from `i386-asm.h` annotate unwind state for the helpers.
- The 64-bit special-call variants preserve the calling-convention registers expected by Windows.

## Control Flow
Each helper computes the target stack depth, touches one address per 4 KiB page while walking downward, and then either adjusts the stack pointer or returns after probing depending on the entry point.

## Dependencies
Depends on Windows guard-page semantics, x86/x86-64 calling conventions, and the shared assembly macros in `i386-asm.h`.

## Integration Points
These helpers are invoked by compiler-generated large-frame or dynamic-stack-growth code on PE targets.

## Risks
A probing or register-preservation bug causes hard crashes or unwinder confusion, so this code is extremely ABI-sensitive.

## Test/Build Signals
Build signal is correct symbol emission and unwind annotations. Runtime signal is safe execution of functions that allocate or probe large stack frames.
