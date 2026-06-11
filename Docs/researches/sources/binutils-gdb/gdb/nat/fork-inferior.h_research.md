# Research: sources/binutils-gdb/gdb/nat/fork-inferior.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/fork-inferior.h`
- Purpose: public interface for inferior creation/startup and the fork-related hooks shared between GDB and GDBserver.
- Important symbols/configuration: `START_INFERIOR_TRAPS_EXPECTED`, callback typedefs `traceme_ftype`, `init_trace_ftype`, `pre_trace_ftype`, `exec_ftype`, and declarations for `fork_inferior`, `startup_inferior`, hook functions, and `trace_start_error*`.
- Dependencies/integration: uses `gdb::function_view`, `ptid_t`, and `target_waitstatus`; comments document non-reentrancy due to vfork-sensitive state.
- Risks/study notes: callers must respect the hook sequencing and the expectation that `fork_inferior` may use `vfork`, which narrows what can safely happen in callbacks.
