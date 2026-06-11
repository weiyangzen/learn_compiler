# Research: sources/bpf-next/arch/m68k/kernel/head.S

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/head.S`
- Early MMU boot path for classic m68k: consumes bootinfo records, classifies CPU/MMU/FPU/machine, builds initial page tables, enables MMU/caches, initializes early serial/console, then enters `start_kernel`.
- Key symbols/macros: exported `kernel_pg_dir`, `availmem`, `m68k_init_mapped_size`, cache mode globals; helpers `mmu_map`, `mmu_map_tt`, `mmu_engage`, table allocators, `get_bi_record`, `serial_*`, `console_*`; heavy `CONFIG_*` branches per platform and CPU family.
- Integration/risk/study notes: tightly coupled to bootinfo tags, page-table bit definitions, trap/vector init, and machine-specific address maps; correctness depends on exact CPU/MMU semantics, temporary mappings, cache attributes, and platform I/O windows. Study the control flow from `__start` through `mmu_init`, `mmu_fixup`, `mmu_engage`, then the machine-specific serial/console paths.
