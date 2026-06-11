# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw_ale.c

Source group: `group-002666-ff34af773877`
Grouped report: `Docs/researches/groups/group-002666-ff34af773877_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_ale.c`
- Implements the CPSW Address Lookup Engine backend: raw table field extraction/writes, unicast/multicast/VLAN entry management, flush/aging logic, register control APIs, rate limiting, and NetCP/K3 policer/classifier setup.
- Important symbols/configuration: `struct cpsw_ale_dev_id` variant table, `vlan_entry_*` field layouts, `cpsw_ale_add_ucast/mcast/vlan`, `cpsw_ale_del_*`, `cpsw_ale_control_{get,set}`, `cpsw_ale_start/stop/create`, and `cpsw_ale_classifier_setup_default`. Dependencies are MMIO, `regmap_field`, timers, and `cpsw_ale.h`.
- Integration/risk notes: almost all lookups are linear scans over ALE entries, so correctness matters more than algorithmic elegance. One subtle risk is that `ale_controls[]` is static global state and is mutated in `cpsw_ale_create()` for NU-switch variants; multiple heterogeneous ALE instances in one kernel would share those modified descriptors.
