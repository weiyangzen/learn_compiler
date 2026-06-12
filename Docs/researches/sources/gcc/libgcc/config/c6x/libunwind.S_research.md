# Research: sources/gcc/libgcc/config/c6x/libunwind.S

## Purpose
This assembly file provides the machine-facing glue for the C6X unwinder. It snapshots/restores saved register sets and wraps the generic unwind entry points in target-specific stack frame setup and teardown.

## Important APIs/Data Structures
Assembly/global entry points: restore_core_regs, \name. Assembly macros: do_call, UNWIND_WRAPPER.

## Control Flow
Execution is split between one restore routine and several wrappers. `restore_core_regs` reloads the saved register image in a carefully ordered sequence so delayed loads and disappearing base registers do not corrupt the restore; each `UNWIND_WRAPPER` saves the full core state, calls the corresponding generic unwind entry point, then tears down the temporary frame and returns.

## Dependencies
The file is largely self-contained and depends mainly on the target assembler/compiler, the libgcc build macros that select it, and the target ABI itself.

## Integration Points
It integrates with libgcc exception handling, especially personality routines, frame unwinding, and stack-state restoration during EH or backtracing.

## Risks
Handwritten assembly is tightly coupled to calling convention, register allocation rules, and instruction semantics; silent ABI drift would break it badly. Unwind metadata decoding is brittle: a wrong register number, stack offset, or opcode interpretation can turn exceptions/backtraces into crashes or corrupted state.

## Test/Build Signals
Primary validation signal is passing exception-handling, forced-unwind, backtrace, and signal-frame unwind tests for the target.
