# Research: sources/bpf-next/arch/powerpc/lib/restart_table.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/lib/restart_table.c`
Linear search over linker-defined restart/soft-mask tables. `search_kernel_soft_mask_table()` returns a boolean for an address range match; `search_kernel_restart_table()` returns the matched fixup PC; both are marked `NOKPROBE_SYMBOL`. Dependencies are the `__start/__stop` section symbols and kprobes exclusion; risk is only O(n) lookup cost and total reliance on correct table population elsewhere.
