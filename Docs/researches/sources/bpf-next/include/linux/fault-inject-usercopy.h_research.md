# Research: sources/bpf-next/include/linux/fault-inject-usercopy.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fault-inject-usercopy.h`
- Purpose: narrow wrapper for fault-injection of usercopy paths.
- Important symbols: `should_fail_usercopy()` is either externally provided under `CONFIG_FAULT_INJECTION_USERCOPY` or compiled to an inline `false`.
- Dependencies/integration: lightweight include on `<linux/types.h>`; meant to be called by copy_to/from_user-related code without forcing broader fault-injection machinery everywhere.
- Risks/study notes: compile-time stubbing means callers can remain unconditional. Behavior is entirely config-gated, so testing needs the specific Kconfig enabled.
