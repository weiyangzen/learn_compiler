# Research: sources/bpf-next/arch/sh/kernel/dwarf.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/dwarf.c`
- Purpose: full DWARF `.eh_frame` unwinder: parses CIE/FDE entries into RB trees, allocates per-frame/per-register state from mempools, executes CFA instructions, and registers a `dwarf-unwinder` early at boot.
- Integration: serves stack tracing, `return_address()`, perf callchains, and module unwind info via `module_dwarf_finalize()/cleanup()`. Risks/study: file explicitly notes DWARF64 and `DWARF_VAL_OFFSET` limitations; malformed data tends to hit `UNWINDER_BUG()`, and unwinding is intentionally cut short across `ret_from_irq` because interrupt-frame DWARF info is considered unreliable.
