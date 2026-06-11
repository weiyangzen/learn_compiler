# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/vt.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/vt.h`
- Purpose: umbrella local include plus rdmavt logging helpers.
- Important symbols: `rvt_pr_info/warn/err` macros route messages through the driver’s PCI device and IB device name; `ibport_num_to_idx()` converts 1-based IB ports to 0-based arrays.
- Dependencies: includes all major local subsystem headers.
- Integration role: shared convenience layer across rdmavt modules.
- Risks: logging macros assume `driver_f.get_pci_dev()` is valid; that requirement is enforced in `check_support(MISC)`.
- Study notes: useful only as glue; most real behavior lives in included modules.
