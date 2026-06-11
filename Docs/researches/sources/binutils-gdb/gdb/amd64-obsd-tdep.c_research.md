# Research: sources/binutils-gdb/gdb/amd64-obsd-tdep.c

Source group: `group-000278-125ffdc19d02`
Grouped report: `Docs/researches/groups/group-000278-125ffdc19d02_research.md`

## `sources/binutils-gdb/gdb/amd64-obsd-tdep.c`
Purpose: OpenBSD/amd64 OSABI support covering signal trampolines, sigcontext layouts, user-thread register save areas, and kernel trap-frame unwinding.

Important symbols/configuration:
- `amd64obsd_sigtramp_p` detects sigtramps heuristically by checking for unmapped/page-local code bytes matching `sigreturn` sequences using either `syscall` or legacy `int $0x80`.
- `amd64obsd_sigcontext_addr` decides whether `%rsp` or saved `%rdi` points to `struct sigcontext` depending on where execution is in the trampoline.
- `amd64obsd_r_reg_offset`, `amd64obsd_sc_reg_offset`, and `amd64obsd_uthread_reg_offset` encode register save layouts for gregset, sigcontext, and libpthread uthread frames.
- `amd64obsd_supply_uthread` / `amd64obsd_collect_uthread` translate between OpenBSD user-thread stacks and `regcache`.
- `amd64obsd_trapframe_*` add a custom kernel trap-frame unwinder keyed by symbols like `calltrap`, `osyscall1`, `Xsyscall`, and `Xintr`.

Dependencies/integration:
- Builds on `amd64_init_abi` and `obsd_init_abi`, installs BSD uthread hooks, SVR4 solib ops, and prepends a kernel-frame unwinder.

Risks:
- Several mechanisms are heuristic or symbol-name based.
- Fixed offsets into thread structures and signal/trap frames are brittle across OS revisions.
- Uthread collection rewrites live stack memory; bad offsets would corrupt state.

Study notes:
- This file is broader than most OSABI layers because OpenBSD exposes both user-thread save formats and kernel trap frames to GDB.
