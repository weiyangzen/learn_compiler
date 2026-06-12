# Research: sources/gcc/libgcc/enable-execute-stack-mprotect.c

## Purpose
`enable-execute-stack-mprotect.c` implements `__enable_execute_stack` by calling `mprotect` on the stack pages covering a trampoline region. It is the active backend for targets that need to mark stack memory executable at runtime.

## Important APIs/data structures
- Exported symbol: `__enable_execute_stack(void *addr)`.
- Static state: `need_enable_exec_stack`, plus lazily initialized `size` and `mask` for page alignment.
- Uses `__LIBGCC_TRAMPOLINE_SIZE__` to compute the affected stack range.

## Control flow
- On Solaris/SVR4, a constructor `check_enabling` queries `_SC_STACK_PROT` and disables later work if the stack is already RWX.
- On other systems the file assumes enablement is needed and always attempts `mprotect`.
- `__enable_execute_stack` computes the start and end pages covering `addr` through the trampoline size, then requests `PROT_READ | PROT_WRITE | PROT_EXEC`.
- Failure aborts deliberately and emits no stderr/stdout diagnostics.

## Dependencies
- Depends on `<sys/mman.h>`, `<unistd.h>`, `<stdlib.h>`, and target macro `__LIBGCC_TRAMPOLINE_SIZE__`.
- Requires functioning `mprotect`, `getpagesize`, and optionally `sysconf(_SC_STACK_PROT)`.

## Integration points
- Called by runtime support for GCC nested-function trampolines or any feature that places executable code on the stack.
- Selected instead of the empty stub when the target/runtime expects explicit permission changes.

## Risks
- Systems enforcing W^X, SELinux, PaX, or similar policies may reject the `mprotect`, causing an abort.
- The namespace note in the source is real: this helper necessarily reaches into process-global VM permissions and cannot be made fully invisible.
- Page-range math depends on correct trampoline-size configuration.

## Test/build signals
- Build-time requirements are modest but the target must expose the VM permission APIs.
- Useful runtime signals are successful nested-function trampoline execution and correct behavior when the stack is already executable.
- Failures surface as aborts on `mprotect` error rather than graceful fallbacks.
