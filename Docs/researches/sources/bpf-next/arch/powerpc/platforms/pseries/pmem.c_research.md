# Research: sources/bpf-next/arch/powerpc/platforms/pseries/pmem.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/pmem.c`
- Purpose: handles pSeries persistent-memory hotplug events by DRC index, attaching or detaching OF nodes under the persistent-memory bus.
- Key symbols/config: `dlpar_hp_pmem()` locates the top-level `ibm,persistent-memory` node, validates the hotplug error log, serializes with `lock_device_hotplug()`, then dispatches to `pmem_drc_add_node()` or `pmem_drc_remove_node()`. Add path acquires/configures/attaches the connector; remove path finds the child node by `ibm,my-drc-index`, detaches it, and releases the DRC.
- Dependencies/integration/risk: relies on generic DLPAR helpers, OF reconfig side effects that create/destroy platform devices, and `machine_arch_initcall()` bus probing. Main study point is that device creation/removal is largely delegated to the OF/DLPAR framework.
