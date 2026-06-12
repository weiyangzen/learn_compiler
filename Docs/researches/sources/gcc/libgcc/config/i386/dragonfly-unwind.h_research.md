# Research: sources/gcc/libgcc/config/i386/dragonfly-unwind.h

## Purpose
Provides fallback DWARF2 unwinding for x86 signal frames on DragonFly BSD by recognizing the platform signal trampoline and rebuilding saved register state from the signal frame.

## Important APIs/Data Structures
- `MD_FALLBACK_FRAME_STATE_FOR` connects the OS-specific fallback into `unwind-dw2.c`.
- The helper identifies a signal trampoline by byte pattern or platform-discovered trampoline range.
- Saved registers and CFA information are reconstructed from `sigcontext`, `ucontext`, or `sigframe` data.

## Control Flow
The helper first decides whether the current return address lies in a known signal trampoline. If so, it interprets the saved machine context, reconstructs the canonical frame address, and records the saved general-purpose registers and return-address column for unwinding.

## Dependencies
Depends on OS-specific signal and machine-context headers plus libgcc unwind internals.

## Integration Points
This header extends the generic unwinder so exceptions or backtraces can cross signal handlers when ordinary unwind tables are absent.

## Risks
Kernel trampoline byte patterns and context layouts are brittle ABI dependencies; an OS change can silently invalidate the fallback.

## Test/Build Signals
Build signal is successful inclusion on the intended OS/architecture combination. Runtime signal is unwinding or backtracing through signal handlers.
