# Research: sources/bpf-next/arch/x86/mm/pgtable_32.c

Source group: `group-000950-2fe02443736a`
Grouped report: `Docs/researches/groups/group-000950-2fe02443736a_research.md`

## `sources/bpf-next/arch/x86/mm/pgtable_32.c`
Purpose: 32-bit x86 helpers for setting kernel PTEs in the swapper page tables and parsing early boot virtual-address-space sizing options.

Important symbols/configuration:
- `set_pte_vaddr()`: walks kernel page tables from `swapper_pg_dir`, installs or clears a PTE, and flushes one kernel TLB entry.
- Globals:
  - `__VMALLOC_RESERVE` default `128 << 20`
  - `__FIXADDR_TOP` default `0xfffff000`
- Early params:
  - `parse_vmalloc()` for `vmalloc=`
  - `parse_reservetop()` for `reservetop=`

Dependencies:
- 32-bit swapper page tables and TLB helpers.
- `reserve_top_address()` and `early_ioremap_init()`.

Integration role:
- Supports early boot address-space layout on 32-bit kernels and provides the primitive used by fixmap setup.

Risks:
- `set_pte_vaddr()` BUGs if any intermediate level is absent; it assumes static kernel page tables already exist.
- `vmalloc=` parsing adds `VMALLOC_OFFSET`, so the effective reserve is not the raw argument value.

Study notes:
- Small file; main relevance is boot-time virtual layout plumbing, not runtime MM policy.
