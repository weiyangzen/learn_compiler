# Research: sources/binutils-gdb/gdb/ppc-linux-nat.c

Source group: `group-000336-7c812df3252a`
Grouped report: `Docs/researches/groups/group-000336-7c812df3252a_research.md`

## `sources/binutils-gdb/gdb/ppc-linux-nat.c`
Purpose: Large native GNU/Linux PowerPC backend handling register fetch/store across many PPC register families, target description discovery, auxiliary vector parsing, and hardware breakpoint/watchpoint management across threads.

Important symbols/configuration:
- Kernel-interface compatibility definitions for absent ptrace constants and HWDEBUG structs.
- Regset/storage types:
  - `gdb_vrregset_t`, `gdb_vsxregset_t`, `gdb_evrregset_t`
- Capability flags:
  - `have_ptrace_getsetvsxregs`
  - `have_ptrace_getvrregs`
  - `have_ptrace_getsetevrregs`
  - `have_ptrace_getsetregs`
  - `have_ptrace_getsetfpregs`
- Per-thread/process state:
  - `arch_lwp_info` with `debug_regs_stale`
  - `ppc_linux_process_info` with requested HW breakpoints/watchpoints
  - `m_installed_hw_bps` tracking per-thread installed HWDEBUG slots
- `ppc_linux_dreg_interface`: one-time detection of `HWDEBUG` vs legacy `DEBUGREG` vs unavailable.
- Register transfer pipeline:
  - address mapping `ppc_register_u_addr`
  - individual/specialized fetch/store for VSX, AltiVec, SPE, regsets, GP/FP, whole PPC state
  - `supply_gregset` / `fill_gregset` and FP equivalents
- Target methods:
  - `fetch_registers`, `store_registers`
  - `read_description`, `auxv_parse`
  - watchpoint/breakpoint capability and insert/remove methods
  - thread/process lifecycle hooks: `low_new_thread`, `low_new_fork`, `low_new_clone`, `low_init_process`, `low_forget_process`, `low_prepare_to_resume`, `low_delete_thread`
  - stop reason hooks: `low_stopped_by_watchpoint`, `low_stopped_data_address`
- Watchpoint condition acceleration:
  - `can_use_watchpoint_cond_accel`, `calculate_dvc`, `check_condition`, `num_memory_accesses`
- `INIT_GDB_FILE (ppc_linux_nat)`: registers the linux native target.

Dependencies:
- Linux ptrace, procfs/uio, Linux-native thread/process infrastructure, PPC target descriptions/regsets/features, expression evaluation (`expop.h`) for condition analysis, hwcap/auxv support.
- Relies heavily on PPC-specific tdep helpers from `ppc-linux-tdep.h` and `arch/ppc-linux-*`.

Integration role:
- This is the native runtime implementation for PPC Linux: it synchronizes kernel ptrace state with regcache, selects featureful target descriptions, and virtualizes hardware debug resources across all LWPs in a process.
- It sits at the intersection of architecture, OS, and multi-threaded debugger control.

Risks:
- Many fallback paths depend on interpreting `errno == EIO`/`ENODATA` as feature absence; wrong errno semantics would disable capabilities session-wide.
- Global `have_ptrace_*` flags are process-wide/session-wide, not per inferior.
- Debug register management is stateful across process/thread maps and stop/resume hooks; missed stale marking would desynchronize installed vs requested watchpoints.
- Condition acceleration only recognizes equality against a constant and relies on expression evaluation side effects/chains; comments note inferior-call detection is incomplete.
- Legacy debugreg interface supports only one watchpoint and has architecture-specific flag encoding.
- Register fetch/store paths combine many ABI families; incorrect regset availability or tdep numbering would silently zero or skip registers in some cases.

Study notes:
- Read this in layers:
  1. Basic register I/O (`fetch_register`, `store_register`, GP/FP wrappers).
  2. Extended regsets (VSX/VMX/SPE/HTM/etc.).
  3. Target description discovery in `read_description`.
  4. Debug register subsystem (`ppc_linux_dreg_interface` + process/thread state + resume-time installation).
- The most nontrivial subsystem is deferred watchpoint installation: GDB records requested state per process, marks threads stale, and only mutates kernel debug registers right before resume.
