# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_device.h

Source group: `group-002425-84b103087881`
Grouped report: `Docs/researches/groups/group-002425-84b103087881_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_device.h`
- Purpose: central type/API header for the LiquidIO device core.
- Important symbols: chip IDs/revisions, `enum lio_fw_state`, `OCT_DEV_*` state constants, `struct octeon_dispatch`, `struct octeon_fn_list`, `struct oct_fw_info`, `struct octeon_sriov_info`, `struct octeon_ioq_vector`, `struct lio_vf_rep_list`, and especially `struct octeon_device`.
- Configuration/protocol: exposes device-state numbering, console limits, BAR1 configuration bits, SR-IOV bookkeeping, devlink/switchdev fields, and driver-private flag helpers.
- Dependencies: includes kernel PCI/interrupt/devlink headers and is consumed almost everywhere in this subset.
- Integration role: this is the master in-memory model of a LiquidIO adapter/VF. It aggregates hardware mappings, queues, dispatch, consoles, firmware metadata, SR-IOV state, work items, and function vectors.
- Risks: `struct octeon_device` is very large and cross-coupled; invariants are spread across many files; state constants and function-pointer contracts must stay aligned with their implementations.
- Study notes: understanding the driver mostly means understanding this struct and the `fn_list` abstraction points populated by chip-specific code.
