# Research: sources/bpf-next/arch/x86/xen/enlighten_pvh.c

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/xen/enlighten_pvh.c`
- Purpose: PVH-specific setup layered on Xen HVM mechanics, especially Dom0 memory-map adjustments and late platform policy.
- Important symbols: `xen_pvh`, `xen_pvh_setup_gsi()`, `pvh_reserve_extra_memory()`, `pvh_arch_setup()`, `xen_pvh_init()`, `mem_map_via_hcall()`.
- Behavior: marks the system as PVH/HVM domain type, imports EFI state, optionally initializes Dom0 VGA console, and for PVH Dom0 converts selected `E820_TYPE_UNUSABLE` ranges into reserved extra RAM for balloon/foreign-mapping use.
- Dependencies/integration: uses Xen physdev/platform/memory ops, boot E820 tables, and shared helpers for consoles/extra memory.
- Risks: the extra-memory rewrite mutates the boot E820 map and can split entries only if space remains in the fixed boot table; this is a policy workaround for safe foreign mappings, not a generic memory discovery path.
- Study notes: this file is short but important for understanding why PVH Dom0 memory maps can differ from native host maps.
