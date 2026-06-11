# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_common.h

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_common.h`
- Purpose: common IDs, speed bitmasks, and broad hardware-family constants.
- Important symbols: PCI vendor/device IDs for multiple AQC generations, `AQ_HWREV_*`, link/EEE masks like `AQ_NIC_RATE_10G` and `AQ_NIC_RATE_EEE_MSK`, and `HW_ATL_NIC_NAME`.
- Dependencies/integration: foundational include for most Atlantic files; device IDs support PCI matching elsewhere, while speed masks are consumed by ethtool/firmware logic.
- Study notes: the header shows one driver spans multiple Aquantia and later Marvell-branded IDs, including Atlantic and Antigua-era parts.
