# Research: sources/binutils-gdb/sim/common/syscall.c

Source group: `group-000602-397a5e69c891`
Grouped report: `Docs/researches/groups/group-000602-397a5e69c891_research.md`

## `sources/binutils-gdb/sim/common/syscall.c`
- Purpose: performs host-side emulation of target syscalls through the generic `host_callback`/`CB_SYSCALL` interface, including argument marshalling, path extraction, file I/O, `stat` translation, pipe creation, process metadata, and limited signal/time support.
- Important symbols: `cb_get_string` fetches NUL-terminated target memory one byte at a time; `get_path` prepends `simulator_sysroot` to absolute paths; `cb_syscall` is the main dispatcher using `cb_target_to_host_syscall`.
- Dependencies: relies heavily on `sim/callback.h` callbacks for memory access, fd I/O, errno translation, signal translation, stat translation, and target endianness storage; uses POSIX headers for host syscalls and structs.
- Integration role: this is a cross-target bridge between simulator or remote target syscall traps and host OS behavior; target-specific syscall-number maps feed the dispatcher through callback translation functions.
- Risks: unsupported syscalls mostly return `ENOSYS`; `get_path`’s absolute-path prefixing uses `memmove(buf + sysroot_len, buf, sysroot_len)`, which only shifts `sysroot_len` bytes rather than the whole path string and looks suspicious for long absolute paths; file transfers chunk at `4096` bytes and depend on repeated `read_mem`/`write_mem` success; `TWORD`/`TADDR` are fixed to host `long`/`unsigned long`, not target-width aware.
- Study notes: some calls intentionally defer behavior to the simulator (`CB_SYS_exit`, self-`kill`); `argv`/`envp` marshalling uses double NUL delimiters; `pipe` writes two target-endian ints into target memory and closes host fds if that write fails.
