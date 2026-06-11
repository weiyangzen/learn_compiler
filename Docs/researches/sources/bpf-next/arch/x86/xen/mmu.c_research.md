# Research: sources/bpf-next/arch/x86/xen/mmu.c

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/xen/mmu.c`
- Purpose: small Xen MMU helpers shared across PV/HVM paths.
- Important symbols: `arbitrary_virt_to_mfn()`, `arbitrary_virt_to_machine()`, `xen_unmap_domain_gfn_range()`.
- Behavior: translates arbitrary kernel virtual addresses to machine addresses, using the fast `virt_to_machine()` path for direct-map addresses and a page-table walk otherwise.
- Dependencies/integration: used by descriptor/MMU code that needs machine addresses even for vmalloc or other non-linear mappings.
- Risks: assumes `lookup_address()` succeeds for non-linear mappings; failure is fatal. `xen_unmap_domain_gfn_range()` only supports the non-PV translation path; PV callers with `pages != NULL` get `-EINVAL`.
- Study notes: this file is a utility layer, not a full MMU implementation.
