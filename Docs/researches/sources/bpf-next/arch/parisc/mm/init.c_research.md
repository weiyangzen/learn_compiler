# Research: sources/bpf-next/arch/parisc/mm/init.c

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/parisc/mm/init.c`
PA-RISC MM bring-up and low-level paging setup. It defines early page tables (`swapper_pg_dir`, `pg0`, optional `pmd0`), parses `mem=` via `mem_limit_func()`, builds memblock state in `setup_bootmem()`, establishes kernel/gateway/fixmap mappings, handles init/rodata permission transitions (`set_kernel_text_rw()`, `free_initmem()`, `mark_rodata_ro()`), manages BTLB setup, and implements space-ID allocation/recycling tied to global TLB flushes.

Key dependencies are Linux memblock/resource APIs, PA-RISC PDC/BTLB/TLB helpers, and kernel section symbols such as `_text`, `__init_begin`, `_end`. Integration-wise this is the arch entrypoint for RAM discovery, resource reservation, virtual layout, strict RWX, and execmem range exposure (`execmem_arch_setup()` uses vmalloc space). Risks/study points: `map_pages()` mixes permission policy with page-table construction and relies on boot-time mapping assumptions; non-`SPARSEMEM` hole merging truncates distant ranges; SID recycling is tightly coupled to `flush_tlb_all()` semantics and differs between SMP and UP.
