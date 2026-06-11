# Research: sources/bpf-next/drivers/pci/hotplug/ibmphp_res.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/ibmphp_res.c`
Purpose: legacy IBM hotplug resource manager that builds per-bus resource/range state from EBDA (`ibmphp_rsrc_init()`), tracks `bus_node` / `range_node` / `resource_node` graphs in global `gbuses`, and supports allocation/removal checks via `ibmphp_add_resource()`, `ibmphp_remove_resource()`, `ibmphp_check_resource()`, `ibmphp_remove_bus()`, `ibmphp_free_resources()`. Dependencies/integration: relies on `ibmphp.h`, `ibmphp_ebda_pci_rsrc_head`, config-space reads in `update_bridge_ranges()`, and hotplug callers that add/remove bridge/device resources; core risk is fragile manual linked-list maintenance (`next` vs `nextRange`), `rangeno == -1` repair paths, PFMem-from-Mem shadowing in `once_over()`, and bus lookup quirks (`find_bus_wprev()` writes a synthetic previous entry).
