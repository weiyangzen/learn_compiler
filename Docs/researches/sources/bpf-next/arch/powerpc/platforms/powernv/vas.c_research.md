# Research: sources/bpf-next/arch/powerpc/platforms/powernv/vas.c

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/vas.c`
Purpose: platform-driver entry point for PowerNV VAS instances, parsing device-tree resources, allocating IRQs, registering fault handling, and maintaining the global instance list. Important symbols are `init_vas_instance()`, `find_vas_instance()`, `chip_to_vas_id()`, `vas_driver`, and `vas_init()`.

Dependencies/integration: depends on `ibm,vas` OF nodes, XIVE IRQ allocation/mapping, per-CPU chip-to-vas-id bookkeeping, and the fault-window setup path. Risks include partial-init leaks/error paths, assumptions about `pdev->num_resources == 4`, and returning raw instance pointers from a list protected only during lookup.
