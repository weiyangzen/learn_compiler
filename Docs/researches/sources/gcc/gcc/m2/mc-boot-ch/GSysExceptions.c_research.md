# Research: sources/gcc/gcc/m2/mc-boot-ch/GSysExceptions.c

## Purpose
Implements the low-level bridge from host signals to Modula-2 exception handler callbacks.

## Important APIs/Data Structures
The file stores callback pointers for many exception categories (`indexProc`, `wholedivProc`, `realvalueProc`, `invalidlocProc`, and others) and exports `SysExceptions_InitExceptionHandlers` plus empty lifecycle hooks. Under `MC_M2` it adapts to the generated `SysExceptions_PROCEXCEPTION` wrapper type from [GSysExceptions.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/m2/mc-boot-ch/GSysExceptions.h); otherwise it accepts raw function pointers. It uses `struct sigaction` instances for `SIGBUS`, `SIGSEGV`, and `SIGFPE`.

## Control Flow
When `HAVE_SIGNAL_H` is present, initialization records the supplied callback set, configures `SA_SIGINFO` handlers, and installs them with `sigaction`. `sigbusDespatcher` maps `SIGSEGV` and `SIGBUS` to `invalidlocProc`. `sigfpeDespatcher` inspects `siginfo_t.si_code` and dispatches to divide-by-zero, overflow, real-value, or index handlers. Without signal support, `SysExceptions_InitExceptionHandlers` becomes an empty stub.

## Dependencies
Depends on `config.h`, `system.h`, `gm2-libs-host.h`, optional generated header `GSysExceptions.h`, and the host signal API (`sigaction`, `siginfo_t`, `SIG*`, `FPE_*`).

## Integration Points
This file provides the runtime hook that lets Modula-2 exception semantics react to host faults and arithmetic exceptions. It sits between OS signals and language-level exception procedures supplied by the runtime or generated code.

## Risks
The signal-dispatch logic uses bitwise `|` tests against `info->si_code`; equality checks would normally be expected, so multiple branches may fire incorrectly. Several stored callbacks such as `rangeProc`, `assignmentrangeProc`, `protectionProc`, and `exceptionProc` are not used by the visible dispatchers. Signal handlers call user-provided callbacks directly, which raises reentrancy and async-signal-safety concerns.

## Test/Build Signals
Build signals are successful compilation on hosts with and without signal support. Runtime validation should intentionally trigger `SIGFPE`, `SIGSEGV`, and `SIGBUS` cases and confirm the correct Modula-2 handler fires without corrupting process state.
