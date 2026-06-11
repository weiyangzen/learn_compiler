# Research: sources/bpf-next/include/linux/compat.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/compat.h`
Purpose: central architecture-neutral declarations/macros for 32-bit compatibility syscalls and compat ABI data structures on 64-bit kernels or mixed-ABI systems.

- Important symbols: `COMPAT_SYSCALL_DEFINE*`/`COMPAT_SYSCALL_DEFINEx` macros, large catalog of `compat_sys_*` syscall prototypes, ABI structs like `compat_iovec`, `compat_sigaction`, `compat_siginfo`, `compat_flock{,64}`, `compat_rusage`, `compat_sigevent`, networking compat structs, and helpers like `compat_ptr()`, `ptr_to_compat()`, `put_compat_sigset()`.
- Configuration: major branching on `CONFIG_ARCH_HAS_SYSCALL_WRAPPER`, `CONFIG_COMPAT`, endianness, time ABI (`COMPAT_USE_64BIT_TIME`), and many arch feature macros (`__ARCH_WANT_*`, `CONFIG_X86_X32_ABI`, etc.).
- Dependencies: pulls in many UAPI/kernel ABI headers plus arch headers (`asm/compat.h`, `asm/siginfo.h`, `asm/signal.h`, `asm/syscall_wrapper.h`).
- Integration role: this is the kernel’s compat ABI nexus; syscall tables, arch glue, signal handling, FS/socket/ioctl layers, and user-copy helpers depend on its layout guarantees.
- Risks: this file is layout-sensitive and endian-sensitive. Structures like `compat_siginfo` and sigset conversion helpers are easy to break across architectures. The syscall aliasing macro machinery also relies on compiler attributes and exact calling conventions.
- Study notes: treat it as ABI surface, not ordinary internal API. The macros split syscall entry into alias/sign-extension/do-work layers, which is key to understanding compat syscall definitions elsewhere.
