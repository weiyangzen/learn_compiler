# Research: sources/binutils-gdb/include/sim/callback.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/callback.h`
- Purpose: host callback and syscall-translation interface for simulators and remote target runtimes.
- Important symbols: `host_callback` vtable with file I/O, tty, stat, process, console, and lifecycle hooks; syscall/errno/open/signal translation maps; `CB_SYSCALL` marshaling struct; canonical syscall numbers `CB_SYS_*`; helper APIs for translation and syscall execution.
- Integration role: decouples simulator core from host OS and from target ABI details; simulator code can translate target syscalls into host actions through this interface.
- Dependencies: `bfd.h` for `enum bfd_endian`, `ansidecl.h`, `stdarg.h`, `stdint.h`, and external `struct stat`.
- Risks/study notes: `host_callback_struct` is ABI-like and large; fd aliasing/pipe bookkeeping is subtle (`fd_buddy`, `ispipe`, `pipe_buffer`); comments note deprecated interfaces (`printf_filtered`); `CB_SYSCALL_INIT` relies on `memset` but this header does not include `<string.h>`.
