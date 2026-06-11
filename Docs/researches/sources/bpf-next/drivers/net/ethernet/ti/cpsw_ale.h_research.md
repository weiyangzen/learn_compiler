# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw_ale.h

Source group: `group-002666-ff34af773877`
Grouped report: `Docs/researches/groups/group-002666-ff34af773877_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_ale.h`
- Public interface for the ALE subsystem, exposing configuration parameters, control enums, entry flags, runtime state, and exported ALE operations.
- Important symbols: `struct cpsw_ale_params`, `struct cpsw_ale`, `enum cpsw_ale_control`, `ALE_*` flags (`ALE_VLAN`, `ALE_SECURE`, `ALE_PORT_HOST`, multicast states), and API entry points like `cpsw_ale_add_vlan`, `cpsw_ale_set_allmulti`, `cpsw_ale_rx_ratelimit_*`, `cpsw_ale_classifier_setup_default`.
- Integration/risk notes: this header codifies hardware assumptions such as `ALE_ENTRY_BITS == 68` and host/slave port bit meanings. `cpsw_ale_get_vlan_p0_untag()` exposes host-port untag state that is later consumed by RX VLAN decapsulation in shared code.
