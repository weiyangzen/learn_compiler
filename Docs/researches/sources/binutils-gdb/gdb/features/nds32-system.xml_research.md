# Research: sources/binutils-gdb/gdb/features/nds32-system.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/nds32-system.xml`
Small NDS32 system-register feature with `ir0`, `itb`, and `ifc_lp`. It layers privileged or control-oriented state onto the base/core+FPU model. Risk is semantic opacity: names are architecture-specific and the file gives no further typing or flag structure, so debugging meaning depends on external architecture knowledge.
