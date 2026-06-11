# Research: sources/binutils-gdb/sim/ppc/emul_unix.c

Source group: `group-000637-b75d8efcd23a`
Grouped report: `Docs/researches/groups/group-000637-b75d8efcd23a_research.md`

## `sources/binutils-gdb/sim/ppc/emul_unix.c`
- Purpose: shared Unix emulation code plus Solaris/PPC and Linux/PPC personality implementations layered on top of common helpers.
- Important symbols: common `_os_emul_data`, `fd_closed`/`fdbad`, `do_unix_*` handlers, `emul_unix_create`; ABI conversion structs `unix_timeval`, `unix_timezone`, `unix_rusage`, `solaris_stat`, `linux_stat`, Solaris/Linux termio/termios structs.
- Solaris side: `convert_to_solaris_stat`, `convert_to_solaris_termio`, `convert_to_solaris_termios`, `do_solaris_ioctl`, `solaris_descriptors`, `emul_solaris`.
- Linux side: `convert_to_linux_stat`, `convert_to_linux_termio`, `convert_to_linux_termios`, `do_linux_ioctl`, `linux_descriptors`, `emul_linux`.
- Configuration/dependencies: extensive `HAVE_*` probing for host syscall/termio support; depends on `emul_generic.h`, device/tree helpers, host libc/syscall headers, and code-generation-style endian helpers like `H2T_4`.
- Integration role: provides generic host-backed syscalls and ABI reformatting for guests whose struct layouts differ from the host; `emul_solaris_create`/`emul_linux_create` reuse the same VM/stack initialization path.
- Risks: `do_unix_gettimeofday` writes timezone data to `tv` instead of `tz`, which looks like a real bug; `do_unix_getrusage` serializes from `host_rusage2` even for `SELF`/`CHILDREN`, so data can be wrong or uninitialized; `do_unix_lseek` uses 32-bit-style argument/return handling; many syscall table entries are no-ops; `do_unix_open` passes guest flags straight to the host, unlike NetBSD’s explicit translation.
- Study notes: this file mixes three concerns: common syscall shims, Solaris ABI marshaling, and Linux ABI marshaling. Read common helpers first, then the OS-specific descriptor tables and struct converters.
