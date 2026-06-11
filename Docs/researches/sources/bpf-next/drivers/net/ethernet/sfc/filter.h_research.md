# Research: sources/bpf-next/drivers/net/ethernet/sfc/filter.h

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/filter.h`
Defines the driver’s hardware-filter description model: match flags, priorities, filter flags, encapsulation types, and the packed `struct efx_filter_spec` with helper initializers/setters. This header is the visible contract used by code like `ef4_filter_rfs()` in `rx.c` to build NIC flow rules. Dependencies are standard Ethernet/IP types and byte-order helpers; actual installation/removal is delegated to NIC-specific filter backends. Risks are mainly semantic: supported match combinations vary by NIC, `dmaq_id` shares space with the drop sentinel, and the bitfield-heavy `efx_filter_spec` is an internal layout that should not be treated as a stable external ABI.
