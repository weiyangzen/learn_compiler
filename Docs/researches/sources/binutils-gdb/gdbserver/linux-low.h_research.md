# Research: sources/binutils-gdb/gdbserver/linux-low.h

Source group: `group-000407-f7d6c21a641c`
Grouped report: `Docs/researches/groups/group-000407-f7d6c21a641c_research.md`

## `sources/binutils-gdb/gdbserver/linux-low.h`
- Purpose: internal contract for Linux `gdbserver` targets. It defines the generic Linux process target class, register-transfer metadata, per-process/per-LWP state, and the architecture hook surface used by files like `linux-m68k-low.cc` and `linux-microblaze-low.cc`.
- Important symbols/configuration: `linux_process_target` is the central class; `regs_info`, `usrregs_info`, `regset_info`, and `regsets_info` describe how a backend transfers registers; `process_info_private` adds Linux-specific per-process state; `lwp_info` is the per-thread/LWP state machine record.
- `lwp_info` is especially important: it tracks stop/expected-stop/suspend state, syscall phase, pending wait status, stop reason, watchpoint addresses, step-over bookkeeping, range-stepping bounds, pending signals, fast tracepoint jump-pad state, and optional `thread_db` handles. The `pending_parent`/`pending_child` helpers encode invariants for unreported fork/vfork/clone relationships.
- Dependencies: pulls in Linux nat/thread-db interfaces, process-service definitions, ptrace type definitions, waitstatus, and tracepoint types. The header is shared by generic Linux logic and arch-specific backends.
- Integration role: the class exposes the full target API override set used by `gdbserver`, while private/protected methods organize Linux-specific wait/resume/step-over logic and the architecture “low” layer. Proc-service and `thread_db` also rely on parts of this interface (`get_regs_info`, TLS/thread handle helpers).
- ABI/binary-tooling relevance: register mapping structures directly define how ptrace register files map into GDB regcaches; `siginfo_fixup`, `read_loadmap`, auxv helpers, and PC helpers exist to bridge host/inferior ABI differences cleanly.
- Risks: correctness depends on maintaining `lwp_info` invariants. Many methods assume exact relationships among `status_pending_p`, `waitstatus`, `relative`, `stop_pc`, and `last_resume_kind`; violating them will likely surface as assertions or misreported remote events. Subclasses must implement required hooks coherently, especially PC/breakpoint/register logic.
- Study notes: use this file as the map for `linux-low.cc`. The private method list effectively outlines the major control-flow phases: event intake, stop-all/unstop-all, step-over, resume, register transfer, watchpoint handling, and arch customization.
