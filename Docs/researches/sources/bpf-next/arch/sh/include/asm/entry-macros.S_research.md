# Research: sources/bpf-next/arch/sh/include/asm/entry-macros.S

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/entry-macros.S`
- Purpose/key symbols: Assembly helper macros for low-level entry code: IRQ disable/enable (`cli`, `sti`), current thread-info lookup, IRQ tracing shims, prefetch selection, and frame-register setup for DWARF unwinding.
- Dependencies/integration/risks: Consumed by `entry.S`-style assembly and conditioned on `CONFIG_CPU_HAS_SR_RB`, `CONFIG_TRACE_IRQFLAGS`, CPU subtype, and `CONFIG_DWARF_UNWINDER`. Risks are register clobber assumptions and duplicated save/restore sequences around tracing calls.
