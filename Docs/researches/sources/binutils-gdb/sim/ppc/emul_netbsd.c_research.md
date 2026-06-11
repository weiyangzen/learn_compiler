# Research: sources/binutils-gdb/sim/ppc/emul_netbsd.c

Source group: `group-000637-b75d8efcd23a`
Grouped report: `Docs/researches/groups/group-000637-b75d8efcd23a_research.md`

## `sources/binutils-gdb/sim/ppc/emul_netbsd.c`
- Purpose: NetBSD/PPC syscall emulation layer for `psim`. It translates guest register arguments and guest memory layouts into host syscalls and simulator actions.
- Important symbols: `_os_emul_data` holds `vm` and syscall table; `write_stat`, `write_statfs`, `write_timeval`, `write_direntries`, `write_rusage` marshal host structs into guest byte order via `H2T` and `emul_write_buffer`; `fd_closed`/`fdbad` implement pseudo-closing of FDs `0..2`.
- Syscall surface: implemented handlers include `read`, `write`, `open`, `close`, `break`, identity queries, `dup*`, `fcntl`, `gettimeofday`, `getrusage`, `fstatfs`, `stat`/`fstat`/`lstat`, `getdirentries`, `lseek`, `__syscall`, and a very narrow `__sysctl`. `netbsd_descriptors` is the ABI dispatch table.
- Configuration/dependencies: heavily gated by `HAVE_*` feature macros and `WITH_NetBSD_HOST`; depends on `emul_generic.h`, VM/device helpers, register accessors, and host headers like `sys/sysctl.h`, `sys/mount.h`, `sys/resource.h`.
- Integration role: `emul_netbsd_create` configures the Open Firmware tree, stack, PC/SP/MSR, binary mapping, and binds `emul_netbsd_syscalls`; `emul_netbsd_system_call` dispatches on guest `gpr[0]`; `emul_netbsd` exports the OS personality.
- Risks: many syscalls are stubbed; `do_sigprocmask` fakes success instead of manipulating masks; `do_kill` halts the CPU rather than forwarding a host signal; `do_ioctl` only supports void/no-arg requests; `do_lstat` writes `struct stat` even on failure, so guest memory may receive uninitialized data; `open` flag translation is hardcoded to old NetBSD values; `__sysctl` only handles `CTL_HW.HW_PAGESIZE` and hardcodes `8192`.
- Study notes: this file is ABI glue, not generic POSIX emulation. The most important reading path is `emul_netbsd_system_call -> emul_do_system_call -> do_* handlers`, then the struct writers for guest-visible layout.
