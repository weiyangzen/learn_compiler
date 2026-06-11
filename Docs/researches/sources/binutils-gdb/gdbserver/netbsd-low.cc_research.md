# Research: sources/binutils-gdb/gdbserver/netbsd-low.cc

Source group: `group-000409-30d614488096`
Grouped report: `Docs/researches/groups/group-000409-30d614488096_research.md`

## `sources/binutils-gdb/gdbserver/netbsd-low.cc`
- Purpose: Generic NetBSD `gdbserver` process target implementation: process launch/resume/wait, ptrace register I/O, memory I/O, software breakpoints, qXfer support, auxv/shared-library enumeration, and basic capability reporting.
- Important symbols/configuration: `netbsd_process_target` methods; `netbsd_ptrace_fun` sets process group and `PT_TRACE_ME`; `resume` uses `PT_SETSTEP/PT_CLEARSTEP/PT_RESUME/PT_SUSPEND` and selects `PT_CONTINUE` vs `PT_SYSCALL`; `netbsd_wait` decodes `PT_GET_SIGINFO` and `ptrace_state_t` events like `TRAP_LWP`, `TRAP_EXEC`, `TRAP_SCE`, `TRAP_SCX`, `TRAP_BRKPT`.
- Dependencies: `target.h`, `netbsd-low.h`, `nat/netbsd-nat.h`, process/thread core types, `hostio`, ELF helpers, qXfer/XML utilities, generic breakpoint layer through `insert_memory_breakpoint/remove_memory_breakpoint`.
- Integration role: OS-level backbone for all NetBSD architecture subclasses. Arch files provide `get_regs_info` and `low_arch_setup`; this file provides the rest of the target contract and calls `initialize_low()` to register `the_netbsd_target`.
- Shared-library discovery: parses auxv (`AT_PHDR`, `AT_PHNUM`), program headers, `PT_DYNAMIC`, dynamic section entries (`DT_DEBUG`, optionally `DT_MIPS_RLD_MAP`), then synthesizes `qXfer:libraries-svr4:read` XML by walking `link_map`.
- Risks: syscall resume selection appears inverted relative to `gdb_catching_syscalls_p` naming and is worth re-reading carefully; `attach` is unimplemented; non-stop, fork, vfork, HW watchpoints are unsupported; library-list code assumes same endianness and only 32/64-bit pointer sizes.
- Study notes: the event decoding path in `netbsd_wait` is the key control-flow hub. The templated auxv/link-map helpers are the most ABI-sensitive part of the file.
