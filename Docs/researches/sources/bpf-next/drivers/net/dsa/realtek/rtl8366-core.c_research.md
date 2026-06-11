# Research: sources/bpf-next/drivers/net/dsa/realtek/rtl8366-core.c

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/rtl8366-core.c`
- Purpose: shared helper library for RTL8366-family Realtek drivers, mainly VLAN member-configuration management and generic ethtool-string/stat plumbing.
- Important symbols/configuration: `rtl8366_obtain_mc()` finds, allocates, or recycles VLAN member-config table entries; exported helpers `rtl8366_set_vlan`, `rtl8366_set_pvid`, `rtl8366_enable_vlan4k`, `rtl8366_enable_vlan`, `rtl8366_reset_vlan`, `rtl8366_vlan_add`, `rtl8366_vlan_del`, plus generic stat/string getters.
- Dependencies: relies entirely on `realtek_priv->ops` hooks supplied by chip drivers (`get_vlan_mc`, `set_vlan_mc`, `get_vlan_4k`, `set_vlan_4k`, `set_mc_index`, `get_mib_counter`, `is_vlan_valid`, enable hooks) and DSA/switchdev VLAN objects.
- Integration role: factorizes common logic so chip drivers such as RTL8366RB only need to implement primitive table/register operations; bridges DSA VLAN requests into Realtek member-config + 4K VLAN table programming.
- Risks: MC-table recycling can replace unused entries based only on current port mappings; `rtl8366_vlan_del()` updates member-config entries but visible code does not also clear the 4K entry; enabling/disabling VLAN and 4K VLAN has ordering assumptions encoded here.
- Study notes: read this together with a concrete chip driver to see how `priv->num_vlan_mc`, `priv->vlan_enabled`, and `priv->vlan4k_enabled` shape behavior.
