# Research: sources/binutils-gdb/gdbsupport/agent.h

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbsupport/agent.h`
- Purpose: public declarations and shared macros for the in-process agent interface.
- Important symbols: `agent_run_command`, `agent_look_up_symbols`, `IPA_SYM_EXPORTED_NAME`, `IPA_SYM`, `IPA_CMD_BUF_SIZE`, `agent_capa` enum, `debug_agent`, `use_agent`.
- Dependencies: `gdbsupport/preprocessor.h` for `STRINGIFY`; consumers must define `IPA_SYM_STRUCT_NAME` before using `IPA_SYM`.
- Integration role: establishes exported symbol naming and capability-bit protocol shared by debugger-side code and agent-side binaries.
- Risks/study notes: macro-based offset computation ties symbol list definitions directly to struct layout; `IPA_CMD_BUF_SIZE` is a protocol limit.
