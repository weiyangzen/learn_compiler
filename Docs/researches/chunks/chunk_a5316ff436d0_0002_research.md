# Chunk Research: chunk_a5316ff436d0_0002

Source path: `sources/valgrind/coregrind/m_syswrap/syswrap-freebsd.c`
Line range: 7821-8135

## Scope

This chunk is the final slice of Valgrind's FreeBSD syscall wrapper implementation. It continues and closes `ML_(syscall_table)`, covering syscall slots 368-602 plus Valgrind's fake signal-return slot 1000, then defines `ML_(get_freebsd_syscall_entry)`.

Most of the visible code is a designated-initializer table mapping FreeBSD syscall numbers to wrapper pairs. Comments identify obsolete (`obs`) and unimplemented (`unimpl`/`unimp`) syscall numbers that intentionally receive no table entry. The chunk ends the FreeBSD-only compilation block with `#endif // defined(VGO_freebsd)`.

## APIs And Data Defined

- `ML_(syscall_table)` entries in this range map `__NR_*` syscall constants to either FreeBSD-specific wrappers via `BSDX_`/`BSDXY` or generic wrappers via `GENX_`/`GENXY`.
- `BSDX_(sysno, name)` creates a table entry with only a `vgSysWrap_freebsd_<name>_before` handler.
- `BSDXY(sysno, name)` creates both `before` and `after` handlers for syscalls with post-call memory/status processing.
- `GENX_` and `GENXY` use generic Valgrind syscall wrappers rather than FreeBSD-specific wrappers. In this chunk they are used for FreeBSD 14 group syscalls when the corresponding `__NR_freebsd14_*` constants exist, for `pdrfork` mapped to `sys_ni_syscall`, and for `renameat2`.
- `ML_(get_freebsd_syscall_entry)(UInt sysno)` is the exported lookup helper declared for FreeBSD builds. It returns a `const SyscallTableEntry *` for implemented wrappers and `NULL` for out-of-range or absent entries.

The syscall families visible in this chunk include extended attributes, access checks, mounts, kernel environment, UUID generation, sendfile, old FreeBSD 11 filesystem-stat compatibility calls, ACLs, signal/context operations, thread primitives, jail operations, POSIX message queues, SCTP helpers, file I/O, memory mapping, shared memory, CPU sets, `*at` path operations, Capsicum capabilities, process descriptors, resource controls, wait6, kqueue/kevent updates, random bytes, file-handle operations, copy/splice-like file range controls, timerfd, kcmp, credential/jail descriptor operations, kexec, and `renameat2`.

## Control Flow

There is no syscall wrapper body control flow in the table entries themselves. The table encodes dispatch metadata consumed by Valgrind's central syscall path.

The lookup flow is:

1. `ML_(get_freebsd_syscall_entry)` computes `syscall_table_size` from `sizeof(ML_(syscall_table)) / sizeof(ML_(syscall_table)[0])`.
2. If `sysno` is less than that array size, it takes `&ML_(syscall_table)[sysno]`.
3. If the selected entry has `before == NULL`, the helper returns `NULL`, treating the slot as absent even though it lies inside the sparse table's allocated range.
4. Otherwise it returns the selected `SyscallTableEntry`.
5. For any `sysno` greater than or equal to the array size, it returns `NULL`.

The designated initializer for `__NR_freebsd_fake_sigreturn` at slot 1000 expands the table size to include sparse holes between the last normal FreeBSD syscall and the fake Valgrind syscall. Those holes are valid array indices but have zero-initialized `before` fields, so they resolve to `NULL`.

Conditional flow is compile-time only: entries for `setgroups` and `getgroups` are present only when `__NR_freebsd14_setgroups` or `__NR_freebsd14_getgroups` are defined.

## State And Data Effects

- The chunk defines static dispatch data, not mutable runtime state.
- Runtime state is affected indirectly when central syscall dispatch uses returned entries to run pre-call and optional post-call wrappers.
- Entries created with `BSDXY` or `GENXY` are expected to validate/mark guest memory before the real syscall and then mark kernel-written output memory after successful return. Examples in this chunk include `extattr_get_*`, `sigaction`, `getcontext`, `swapcontext`, `kmq_timedreceive`, `pread`, `shm_open`, `cpuset_get*`, `openat`, capability getters, `pselect`, resource-control getters, `wait6`, stat-family calls, `kevent`, `getrandom`, file-handle readlink/stat calls, `__sysctlbyname`, `aio_readv`, timerfd getters, `getrlimitusage`, and `pdwait`.
- Entries created with `BSDX_` or `GENX_` only install pre-call handling. These still may validate inputs, adjust syscall arguments, check file-descriptor policy, set failure status, or record Valgrind bookkeeping before allowing the kernel call.
- Commented obsolete and unimplemented syscall slots intentionally leave zero-filled entries. Their state effect is that the caller will receive `NULL` from the FreeBSD lookup helper and fall back to Valgrind's bad-syscall handling.

## Dependencies

- `SyscallTableEntry`, `GENX_`, `GENXY`, `BSDX_`, and `BSDXY` are defined in `sources/valgrind/coregrind/m_syswrap/priv_types_n_macros.h`.
- Every named wrapper in this table must have matching `vgSysWrap_freebsd_*` or `vgSysWrap_generic_*` pre/post functions generated by the wrapper macros earlier in this file or in generic syscall wrapper code.
- `__NR_*` constants come from the FreeBSD syscall-number headers included elsewhere in the build. Compile-time guards around FreeBSD 14 group syscalls are necessary because those constants are not always available.
- `ML_(get_freebsd_syscall_entry)` is declared in `priv_types_n_macros.h` under `VGO_freebsd` and called by the central `get_syscall_entry` in `sources/valgrind/coregrind/m_syswrap/syswrap-main.c`.
- The fake signal-return entry depends on the FreeBSD-specific `sys_fake_sigreturn` wrapper and the Valgrind-reserved `__NR_freebsd_fake_sigreturn` number.

## Risks And Invariants

- The syscall number in each `__NR_*` macro must match the comment and FreeBSD ABI. A wrong number silently dispatches the wrong wrapper for a client syscall.
- Sparse table holes are intentional. Any lookup change that returns a zero-initialized table entry instead of `NULL` for `before == NULL` would bypass bad-syscall handling and likely dereference a null handler.
- `BSDX_` versus `BSDXY` is semantically important. Choosing `BSDX_` for a syscall that writes guest memory can miss post-call definedness updates; choosing `BSDXY` requires a correct post wrapper.
- Compatibility entries such as `freebsd11_*`, `freebsd13_swapoff`, and FreeBSD 14 `getgroups`/`setgroups` need to preserve version-specific ABI structure layouts and syscall numbers.
- The fake sigreturn entry at index 1000 makes `syscall_table_size` much larger than the highest normal syscall. This is safe only because holes are checked by `sys->before == NULL`.
- `pdrfork` is deliberately mapped to `sys_ni_syscall` because the nearby comment says rfork support is partial. Implementing or remapping it requires cross-checking rfork/pd semantics outside this chunk.
- The visible `pdwait` post wrapper just above the table appears to gate `wrusage`/`infop` marking using later arguments; correctness of that wrapper's argument tests is outside the table but directly affects the `BSDXY(__NR_pdwait, sys_pdwait)` entry in this range.

## Unresolved Cross-Chunk References

- The start of `ML_(syscall_table)`, syscall slots 0-367, macro undefinitions, and most wrapper bodies are in earlier chunks of `syswrap-freebsd.c`.
- The definitions of `PRE(...)`, `POST(...)`, and individual wrappers named by this table are outside this requested range, so detailed per-syscall memory annotations cannot be verified from this chunk alone.
- Central dispatch behavior after this helper returns `NULL` or a valid entry is implemented in `syswrap-main.c`, not here.
- FreeBSD syscall-number availability and ABI versioning come from included platform headers outside this chunk.
- The exact semantics of fake sigreturn and the reason for reserving slot 1000 depend on earlier FreeBSD signal-wrapper code.
