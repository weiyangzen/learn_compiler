# Research: sources/gcc/gcc/ada/sigtramp.h

## Purpose
`sigtramp.h` defines the common GNAT signal trampoline interface and documents the unwinding model that lets signal frames disappear from Ada backtraces.

## Important APIs/data structures
- Typedef `__sigtramphandler_t` for the real signal-handler signature.
- Exported trampoline API `__gnat_sigtramp(int signo, void *siginfo, void *sigcontext, __sigtramphandler_t *handler)`.
- Optional VxSim hook `__gnat_set_is_vxsim(int)` gated by `__HANDLE_VXSIM_SC`.

## Control flow
The header itself contains no executable logic. Its main functional content is the detailed contract comment: `__gnat_sigtramp` is invoked from an established signal handler, may set up handcrafted CFI, then calls the real handler while making the unwinder jump from the trampoline frame back to the interrupted user frame.

## Dependencies
- Only standard C/C++ linkage guards and target preprocessor checks.
- Downstream implementations live in the various `sigtramp-*.c` files.

## Integration points
- Shared by all platform-specific signal trampoline implementations.
- Used by GNAT signal-management code in both tasking and non-tasking runtimes.

## Risks
- The conceptual contract is simple but strict: all implementations must preserve the documented unwinder illusion or backtraces and exception propagation degrade.
- The VxSim hook introduces an extra target-specific state path that implementations must honor consistently.

## Test/build signals
- Build signal is successful inclusion by all trampoline implementations.
- Runtime signal is consistent unwinder behavior across OS-specific `sigtramp` back ends.
