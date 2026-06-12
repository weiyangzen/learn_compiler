# Research: sources/gcc/gcc/ada/sigtramp-vxworks-target.h

## Purpose
`sigtramp-vxworks-target.h` contains the target-specific assembly/CFI macro layer shared by VxWorks signal trampoline implementations. It abstracts the per-CPU register numbers, offsets, frame setup, and symbol boilerplate needed to generate `__gnat_sigtramp_common`.

## Important APIs/data structures
- Register-number and return-column constants for PPC, ARM/AArch64, i386, and x86-64.
- CFA-selection macro `CFI_DEF_CFA`.
- Architecture-specific `CFI_COMMON_REGS`, `SIGTRAMP_BODY`, `SIGTRAMP_START`, and `SIGTRAMP_END`.
- Helper macros `STR`, `S`, `TAB`, `CR`, and `TCR`.

## Control flow
This header is purely compile-time metaprogramming. Preprocessor branches select the target family, define how interrupted registers are represented in DWARF CFI, and define the trampoline body that establishes the CFA register, invokes the real signal handler, and then returns through a dummy path that should normally never execute.

## Dependencies
- Consumed from `sigtramp-vxworks.c`.
- Relies on target register-offset macros from VxWorks headers such as `regs.h` / `regsSimlinux.h`.
- Assumes assembler support for `.cfi_*` directives and per-target instruction syntax.

## Integration points
- Centralizes all CPU-specific trampoline logic for VxWorks so the higher-level C wrapper can stay focused on locating the right register set.
- Determines whether unwinding through VxWorks signal frames works on each supported CPU.

## Risks
- This file is the highest ABI-risk component in the sigtramp stack: a wrong register number, offset, or return column breaks unwinding.
- Because many architectures are encoded in macro text, maintenance errors can go unnoticed until a rarely tested target is exercised.

## Test/build signals
- Build signals are per-architecture successful assembly expansion.
- Runtime signals are architecture-specific unwind/backtrace tests across VxWorks signal handlers, including VxSim variants where applicable.
