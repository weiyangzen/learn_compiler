# Research: sources/bpf-next/arch/x86/include/asm/bug.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/bug.h`
- Purpose: x86 bug/WARN trap encoding layer, including `UD2`-based bug table entries and formatted WARN support.
- Important symbols: opcodes `ASM_UD2`, `ASM_UDB`, bug codes `BUG_UD*`, `_BUG_FLAGS`, `BUG()`, `__WARN_FLAGS`, x86-64 formatted WARN support via `DECLARE_STATIC_CALL(WARN_trap, __WARN_trap)`, `__WARN_printf`, `WARN_ONCE`.
- Dependencies/integration: plugs into generic bug infrastructure, objtool/instrumentation annotations, static calls, and `struct bug_entry` ABI.
- Risks/study notes: emitted `__bug_table` layout is binary-tooling relevant; config combinations (`CONFIG_GENERIC_BUG`, `CONFIG_DEBUG_BUGVERBOSE*`, `CONFIG_X86_64`) materially change emitted metadata.
