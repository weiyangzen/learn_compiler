# Research: sources/bpf-next/arch/hexagon/kernel/vm_init_segtable.S

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/vm_init_segtable.S`
Purpose: statically linked initial segment/page tables for early boot. Key items: macros for 16MB big-kernel pages and device mappings, `swapper_pg_dir` preinitialized mostly invalid, optional early UART window, `_K_init_segtable` mapping the kernel virtual region starting at `0xC0000000` to physical memory in 4MB increments, and `_K_io_map` placeholder slots. Dependencies/integration: consumed by `head.S` and later copied into new PGDs. Risks/study: table contents are highly address-plan-specific; comments and disabled code show early-device mappings are intentionally sparse.
