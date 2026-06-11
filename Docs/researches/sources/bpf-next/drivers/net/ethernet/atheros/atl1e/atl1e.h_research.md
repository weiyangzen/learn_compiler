# Research: sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e.h

Source group: `group-002396-08b0e7c92da5`
Grouped report: `Docs/researches/groups/group-002396-08b0e7c92da5_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e.h`
Purpose: shared header for `atl1e`, defining descriptors, RX page model, adapter/hardware state, wake/error codes, and MMIO helpers.
Important symbols/configuration: `struct atl1e_tpd_desc`, `struct atl1e_recv_ret_status`, TX/RX ring/page descriptors, `struct atl1e_hw`, and feature/advertisement constants. Dependencies mirror `atl1c` but with a different RX architecture (page-based rather than separate RFD/RRD rings).
Risks/study notes: `AT_TPD_TAG_TO_VLAN_TAG` visibly references `_tdp` instead of `_tpd`, suggesting a typo; `AT_READ_REG` here returns a value directly, unlike the hibernate-aware `atl1c` macro set, so cross-driver assumptions do not transfer cleanly.
