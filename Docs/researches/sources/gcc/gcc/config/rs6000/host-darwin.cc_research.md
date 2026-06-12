# Research: sources/gcc/gcc/config/rs6000/host-darwin.cc

## Purpose
This source file implements Darwin/PowerPC host-specific signal handling for GCC itself. Its main job is to distinguish stack-overflow faults from ordinary segmentation faults and to install an alternate signal stack plus a SIGSEGV handler through the host hooks layer.

## Important APIs/Data Structures
- `segv_crash_handler(int)` is the fallback handler used if the primary fault analysis itself triggers another SIGSEGV.
- `segv_handler(int, siginfo_t *, void *)` inspects the Darwin `ucontext_t` machine state and decodes the faulting instruction to classify stack exhaustion.
- `darwin_rs6000_extra_signals(void)` allocates an alternate signal stack with `xmalloc`, registers it with `sigaltstack`, and installs the SIGSEGV action.
- `MC_FLD(x)` abstracts differences between older and newer Darwin `mcontext_t` field names.
- `HOST_HOOKS_EXTRA_SIGNALS` is overridden to point at `darwin_rs6000_extra_signals`, and the file exports `const struct host_hooks host_hooks = HOST_HOOKS_INITIALIZER;`.

## Control Flow
During host initialization, GCC uses `HOST_HOOKS_EXTRA_SIGNALS` to call `darwin_rs6000_extra_signals`, which sets up the alternate signal stack and installs `segv_handler`. On SIGSEGV, `segv_handler` first swaps in `segv_crash_handler` to survive recursive faults, then reads the faulting instruction from `srr0`. If the opcode matches one of several stack-growth store patterns used by GCC prologues, it reports out-of-stack-space, suggests a shell-specific command to raise the stack limit, and exits or aborts. Otherwise it prints the fault address and PC and reports a generic internal segmentation-fault error.

## Dependencies
- Includes GCC host infrastructure headers `hosthooks.h`, `hosthooks-def.h`, and `config/host-darwin.h`.
- Uses Darwin system headers and types such as `ucontext_t`, `siginfo_t`, `sigaction`, and `sigaltstack`.
- Relies on GCC diagnostics/runtime helpers including `internal_error`, `fatal_error`, `fnotice`, `fancy_abort`, `global_dc`, and `xmalloc`.
- Assumes PowerPC Darwin machine-context fields like `dar`, `srr0`, and the `ss`/`es` substructures.

## Integration Points
- Compiled into host-side GCC binaries for Darwin/PowerPC, not target-generated code.
- Interacts with the compiler's global diagnostic and abort machinery when fatal host faults occur.
- The signal hook integrates with the generic host-hooks framework so the rest of GCC does not need Darwin-specific signal-setup code.

## Risks
- Instruction decoding is deliberately heuristic and only covers the stack-growth instruction shapes GCC itself emits; unusual prologues or future codegen changes could cause stack overflows to be misreported as generic crashes.
- The handler dereferences the saved program counter directly, so corrupt or unmapped contexts can recurse into the crash handler.
- Shell-specific advice is hardcoded and may drift from actual shell behavior or user environments.

## Test/Build Signals
- Host builds for Darwin/PowerPC should link this file and expose the `host_hooks` object without duplicate hook definitions.
- Stress tests that intentionally exhaust stack space are the clearest signal that the specialized diagnostic path still works.
- Generic SIGSEGV handling should still produce an internal error with fault address and PC when the crash is not stack-related.
