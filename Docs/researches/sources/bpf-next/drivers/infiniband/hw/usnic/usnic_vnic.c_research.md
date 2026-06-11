# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_vnic.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_vnic.c`
Purpose: resource discovery/allocation layer for Cisco usNIC virtual NICs. It wraps `vnic_dev`, PCI BAR mappings, and per-resource ownership tracking for WQ/RQ/CQ/interrupt resources.

Important symbols: `struct usnic_vnic`, `_to_vnic_res_type()`, `usnic_vnic_get_resources()`, `usnic_vnic_put_resources()`, `usnic_vnic_alloc()`, `usnic_vnic_free()`, and resource-spec helpers such as `usnic_vnic_res_spec_satisfied()`. Resource chunks track total/free counts and individual `usnic_vnic_res` objects with `owner` pointers.

Dependencies/integration: depends on PCI helpers, `vnic_dev`/`vnic_resource` APIs, and the enum/table macros from `usnic_vnic.h`. Discovery maps MMIO BARs, registers the vNIC device, queries firmware resource counts, and exposes them to higher usNIC layers.

Risks/study notes: concurrency is limited to `res_lock` around resource ownership, so higher-level object lifetime still matters. Error unwinding is manual and spans BAR mappings, `vnic_dev`, and per-resource allocations. `usnic_vnic_get_index()` uses `devfn - 1`, which is device-layout-specific and worth validating against surrounding driver assumptions.
