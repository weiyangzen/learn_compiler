# Research: sources/gcc/config/futex.m4

## Purpose
`futex.m4` decides whether GCC should use Linux futex and `gettid` system calls in supported runtimes.

## Important APIs/data structures
It defines `GCC_LINUX_FUTEX([SHELL-CODE_HANDLER])`. Important state is `enable_linux_futex`, driven through `GCC_ENABLE(linux-futex, default, ...)`.

## Control flow
The macro first checks the target triple for Linux or uClinux. In `default` mode it attempts to link a program that uses `SYS_gettid` and `SYS_futex`; if that succeeds it then probes whether pthread support appears NPTL-like, warning non-cross builds if the runtime may not support the syscalls. In explicit `yes` mode it requires the syscall link test to pass or errors out. Unsupported targets force `enable_linux_futex=no`. If the final decision is yes, the caller-supplied shell action runs.

## Dependencies
It depends on canonical target names, compile/link tests against `<sys/syscall.h>` and `<unistd.h>`, and optionally `getconf GNU_LIBPTHREAD_VERSION`.

## Integration points
Expanded configure scripts use the result to enable futex-backed synchronization paths in GCC runtimes or libraries.

## Risks
The macro uses a mix of compile-time syscall visibility and runtime library heuristics, so kernels, libcs, and cross environments can disagree. The warning path explicitly admits uncertainty about futex availability.

## Test/build signals
Signals include configure warnings or errors around `--enable-linux-futex`, and downstream runtime code being conditionally enabled only when the probe succeeded.
