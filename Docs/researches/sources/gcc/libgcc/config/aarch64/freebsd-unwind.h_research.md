# Research: sources/gcc/libgcc/config/aarch64/freebsd-unwind.h

## Purpose
This header implements FreeBSD-specific fallback unwinding for AArch64 signal frames.

## Important APIs/Data Structures
It defines `MD_FALLBACK_FRAME_STATE_FOR` as `aarch64_freebsd_fallback_frame_state` and uses FreeBSD `sigframe`, `ucontext`, and `mcontext_t` layouts plus the alternate return-column macro `__LIBGCC_DWARF_ALT_FRAME_RETURN_COLUMN__`.

## Control Flow
It lazily determines the `sigtramp` address range through `sysctl(KERN_PROC_SIGTRAMP)`, then the fallback handler checks whether `context->ra` lies inside that range. If so, it interprets the current CFA as a `sigframe`, points CFA recovery at the saved machine context, marks integer registers as saved offsets, records ELR as the alternate return address column, and marks the frame as a signal frame.

## Dependencies
It depends on `aarch64-unwind.h`, FreeBSD headers such as `<machine/frame.h>` and `<sys/sysctl.h>`, and the kernel’s `sigtramp` ABI.

## Integration Points
This is the FreeBSD OS-specific layer on top of the common AArch64 unwind extension logic. The generic unwinder uses it when no DWARF FDE is available.

## Risks
It is tightly bound to FreeBSD kernel/user ABI structures and to the runtime discoverability of `sigtramp`. If that sysctl or frame layout changes, asynchronous exception unwinding through signal frames can fail.

## Test/Build Signals
Build signals are successful inclusion of the FreeBSD-specific headers. Runtime signals are correct unwinding through signal handlers, especially recovery of saved GPRs, SP, and ELR from `mcontext_t`.
