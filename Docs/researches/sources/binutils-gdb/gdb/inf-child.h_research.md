# Research: sources/binutils-gdb/gdb/inf-child.h

Source group: `group-000320-815799b3f400`
Grouped report: `Docs/researches/groups/group-000320-815799b3f400_research.md`

## `sources/binutils-gdb/gdb/inf-child.h`
- Purpose: abstract interface for native child targets, defining the overridable process-control surface and the common helper API exported by `inf-child.c`.
- Important symbols/configuration: abstract class `inf_child_target`, required overrides (`fetch_registers`, `store_registers`, `create_inferior`, `attach`), and helper declarations `host_status_to_waitstatus`, `add_inf_child_target`, `inf_child_open_target`.
- Dependencies: inherits from `memory_breakpoint_target<process_stratum_target>`, so software breakpoint behavior is layered into native process targets by default.
- Integration role: establishes the contract used by concrete backends such as `inf_ptrace_target`.
- The protected `maybe_unpush_target` documents a subtle invariant: callers should have already cleared PID state before using it after mourn/detach.
- Risks/study notes: this header is mostly architectural scaffolding; the main thing to study is which methods are intentionally defaulted in `inf-child.c` versus which are left purely target-specific.
