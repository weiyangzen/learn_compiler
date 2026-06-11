# Research: sources/binutils-gdb/gdb/linux-nat.h

Source group: `group-000324-45bd1164d3fd`
Grouped report: `Docs/researches/groups/group-000324-45bd1164d3fd_research.md`

## `sources/binutils-gdb/gdb/linux-nat.h`
- **Purpose:** Public/native interface for the Linux LWP target layer. It defines the abstract `linux_nat_target` API, the per-LWP state container `lwp_info`, and exported helpers used by other GDB Linux components.
- **Important symbols/configuration:** `linux_nat_target` overrides major `target_ops`/`inf_ptrace_target` hooks: inferior lifecycle, wait/resume, xfer, async/non-stop, fileio, thread events, fork/clone, and breakpoint/watchpoint reporting. Its `low_*` virtuals are the arch-specific extension points. `lwp_info` stores ptrace/LWP state: `ptid`, pending `status`/`waitstatus`, stop/resume flags, step state, stop reason, watchpoint address cache, syscall entry/return state, cached CPU core, and `arch_private`.
- **Dependencies:** Includes `nat/linux-nat.h`, `inf-ptrace.h`, `target.h`, and `<signal.h>`. It assumes surrounding GDB types such as `ptid_t`, `target_waitstatus`, `thread_info`, `CORE_ADDR`, and intrusive-list/range helpers.
- **Integration role:** This header is the contract between generic Linux-native logic in `linux-nat.c` and concrete per-architecture nat backends. It also exposes utility entry points (`all_lwps`, `linux_stop_and_wait_all_lwps`, `linux_nat_switch_fork`, `linux_nat_get_siginfo`) for sibling Linux modules.
- **Risks:** `lwp_info` has many interdependent flags (`stopped`, `resumed`, `signalled`, `must_set_ptrace_flags`, `last_resume_kind`, `status`, `waitstatus`); incorrect transitions would break wait/resume semantics. The class is intentionally shareable and layered below thread_db, so ownership/order assumptions matter.
- **Study notes:** Treat `linux_nat_target` as the behavior surface and `lwp_info` as the state surface. The `low_*` hooks tell you exactly what architecture backends are expected to customize and what the common layer owns.
