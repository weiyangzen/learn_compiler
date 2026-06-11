# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_hw.h

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_hw.h`
- Purpose: core hardware abstraction layer for Atlantic NICs, defining capabilities, runtime state, statistics, filter slot layout, and the HW/FW operation tables.
- Important symbols: `struct aq_hw_caps_s`, `struct aq_hw_s`, `struct aq_hw_ops`, `struct aq_fw_ops`; filter location partitions `AQ_RX_FIRST_LOC_*`; flag bits like `AQ_HW_FLAG_ERR_UNPLUG`, media types, loopback flags, and chip-feature macros.
- Dependencies/integration: nearly every Atlantic subsystem depends on this API boundary. `aq_main.c`, `aq_ethtool.c`, `aq_filters.c`, `aq_macsec.c`, and `aq_hw_utils.c` all consume these contracts.
- Risks/study notes: most callbacks are optional and guarded ad hoc by callers, so capability mismatches are a recurring concern; the fixed RXNFC location partitioning is a visible ABI between software rule management and hardware programming.
