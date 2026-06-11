# Research: sources/bpf-next/arch/loongarch/kernel/genex.S

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/genex.S`
Purpose: exception/vector entry stubs and generic exception handler boilerplate. Important symbols are `__arch_cpu_idle`, `handle_vint`, `except_vec_cex`, `handle_sys`, and the `BUILD_HANDLER` macro-generated handlers (`handle_ade`, `handle_fpe`, `handle_lsx`, etc.); each saves full state, optionally snapshots BADV/FCSR, and dispatches to `do_*` C handlers. Dependencies are stackframe save/restore macros, pt_regs offsets, and external C handlers such as `do_vint`/`do_ade`. Integration role: first assembly landing point for interrupts and synchronous exceptions, including idle-interrupt PC fixup logic. Risks/study notes: unwind metadata is custom via emitted `.data` words for handler ranges, and the idle interrupt region special-case mutates saved ERA to avoid re-entering `idle`.
