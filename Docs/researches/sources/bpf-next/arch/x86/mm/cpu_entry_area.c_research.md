# Research: sources/bpf-next/arch/x86/mm/cpu_entry_area.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/mm/cpu_entry_area.c`
Purpose: builds per-CPU `cpu_entry_area` mappings for GDT, TSS, entry/exception stacks, and debug store. Important symbols: `get_cpu_entry_area()`, `cea_set_pte()`, `cea_map_percpu_pages()`, `setup_cpu_entry_area()`, `setup_cpu_entry_areas()`, plus randomized `_cea_offset` on x86-64 when KASLR is enabled. Dependencies/integration: tied to fixmap/page-table setup, KASAN shadow population, per-CPU data, AMD memory-encryption exception stacks, and final `sync_initial_page_table()`. Risks: entry-area mappings are part of hard entry/IST assumptions, so page attributes, alignment, and TSS contiguity `BUILD_BUG_ON`s are correctness-critical; the offset randomization loop is simple but O(n²).
