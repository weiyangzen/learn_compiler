# Research: sources/bpf-next/arch/x86/lib/usercopy.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/lib/usercopy.c`
- Purpose: NMI-safe `copy_from_user` variant that disables page faults around the copy.
- Important symbols: `copy_from_user_nmi()`, instrumentation hooks `instrument_copy_from_user_before/after`.
- Dependencies/integration: Uses `__access_ok()`, `nmi_uaccess_okay()`, `pagefault_disable()/enable()`, and `raw_copy_from_user()`. Exported GPL-only.
- Risks/study notes: Faults abort the copy instead of resolving via normal page-fault machinery. The function is broader than NMI-only use, but its semantics are intentionally stricter than regular usercopy helpers.
