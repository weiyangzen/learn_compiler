# Research: sources/bpf-next/arch/alpha/mm/init.c

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/alpha/mm/init.c`
Initializes Alpha page tables, VPTB self-map, console callback remapping, and zone limits. Important routines are `pgd_alloc`, `switch_to_system_map`, `callback_init`, `arch_zone_limits_init`, `paging_init`, and `srm_paging_stop`; the code explicitly preserves the original PCB to restore SRM console mappings later. Dependencies include HWRPB/CRB console metadata, boot-time page-table constructors, memblock, and Alpha console/TLB helpers. Risks center on early-boot address arithmetic and assumptions about console remap size/page-table depth.
