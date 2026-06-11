# Research: sources/bpf-next/arch/arm/include/asm/bug.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/bug.h`
Purpose: ARM `BUG()` implementation and fault-hook declarations. Important symbols include `BUG_INSTR_VALUE`/`BUG_INSTR()`, verbose vs non-verbose `__BUG` emission into `__bug_table`, `die()`, `arm_notify_die()`, and fault hook registration APIs. Depends on opcode encoders, linkage, and generic `bug.h`; this ties assertion failures to undefined-instruction traps and exception reporting. Risks/study: emitted trap opcodes differ for ARM vs Thumb2, and `CONFIG_DEBUG_BUGVERBOSE` materially changes metadata layout.
