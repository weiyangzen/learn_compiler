# Research: sources/bpf-next/lib/fault-inject-usercopy.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/fault-inject-usercopy.c`
- Purpose: dedicated fault-injection knob for usercopy paths.
- Important symbols/config: singleton `fail_usercopy.attr`, boot param hook `setup_fail_usercopy()`, optional debugfs creator `fail_usercopy_debugfs()`, and exported predicate `should_fail_usercopy()`.
- Dependencies/integration: built on the generic fault-injection core in `fault-inject.c`; debugfs support is conditional on `CONFIG_FAULT_INJECTION_DEBUG_FS`.
- Risks/study notes: behavior is global rather than per-subsystem, and all policy comes from the shared `fault_attr` semantics.
