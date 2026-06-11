# Research: sources/bpf-next/arch/x86/kernel/setup_percpu.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/setup_percpu.c`
- Purpose: early x86 per-CPU area bring-up. Defines/export per-CPU CPU number and per-CPU base offset, allocates the first percpu chunk, populates offsets, and switches the boot CPU from early static data to real per-CPU storage.
- Important symbols/config: `cpu_number`, `this_cpu_off`, `__per_cpu_offset[]`; `PERCPU_FIRST_CHUNK_RESERVE` differs on `CONFIG_X86_64`; `pcpu_need_numa()` only on `CONFIG_X86_32`; allocator choice depends on `pcpu_chosen_fc`, `CONFIG_NUMA`, `CONFIG_X86_32/64`.
- Dependencies: generic percpu allocators (`pcpu_embed_first_chunk()`, `pcpu_page_first_chunk()`), early CPU/node topology (`early_cpu_to_node()`), APIC/NUMA early maps, GDT setup on 32-bit, page-table sync helpers.
- Integration role: foundational boot path for SMP, NUMA, APIC ID maps, node masks, and later per-CPU consumers; `switch_gdt_and_percpu_base()` is the point where boot CPU starts using final per-CPU state.
- Risks/study notes: allocation fallback/panic paths are critical; 32-bit NUMA chooses page allocator to avoid vmalloc sparsity; early per-CPU maps are explicitly nulled once copied, so later code must not depend on early arrays.
