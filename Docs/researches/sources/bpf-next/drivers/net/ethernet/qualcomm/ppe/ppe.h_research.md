# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/ppe/ppe.h

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/ppe/ppe.h`
Purpose: minimal shared device state for PPE. The core symbol is `struct ppe_device`, which packages `dev`, `regmap`, clock rate, port count, debugfs root, and a flexible array of ICC paths sized by `num_icc_paths`. Study notes: the `__counted_by` annotation matters for bounds-aware tooling and reflects that allocation is done with `struct_size()` in probe.
