# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_ethtool.c

Source group: `group-002626-da71859bf5dc`
Grouped report: `Docs/researches/groups/group-002626-da71859bf5dc_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_ethtool.c`
- Purpose: ethtool implementation for diagnostics, statistics, register dumps, EEPROM/WOL, pause settings, channels/rings, coalescing, LED identify, and firmware dump control.
- Important symbols/configuration: stats string tables, `qlcnic_ethtool_ops`, `qlcnic_sriov_vf_ethtool_ops`, `qlcnic_ethtool_failed_ops`, `qlcnic_get_regs()`, `qlcnic_diag_test()`, `qlcnic_get_ethtool_stats()`, `qlcnic_set_dump()`, `qlcnic_set_channels()`, `qlcnic_set_ringparam()`.
- Dependencies: broadest file in the subset; branches repeatedly on 82xx vs 83xx and depends on link helpers, loopback helpers, firmware dump helpers, DCB/eSwitch stats helpers, and hardware register accessors from other qlcnic files.
- Integration role: this is the user-facing operational surface. It exposes internal queue/register state for debugging, drives offline tests, and lets administrators trigger firmware reset/dump paths that route back into the 83xx IDC/reset machinery.
- Risks and study notes: many handlers have generation-specific behavior and asymmetric support; `qlcnic_set_link_ksettings()` is worth reviewing because its restart/update flow is inverted-looking; 83xx `get_eeprom()` returns success without data while `get_eeprom_len()` still reports full flash size; offline diagnostics temporarily reconfigure rings/interrupts and depend on `__QLCNIC_RESETTING` for serialization.
