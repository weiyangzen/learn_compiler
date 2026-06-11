# Research: sources/bpf-next/net/bridge/netfilter/nft_meta_bridge.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/nft_meta_bridge.c`
Purpose: nftables bridge-family `meta` expression extension adding bridge-specific getters/setters beyond generic nft meta support.

Important symbols/configuration: getter supports `NFT_META_BRI_IIFNAME`, `NFT_META_BRI_OIFNAME`, `NFT_META_BRI_IIFPVID`, `NFT_META_BRI_IIFVPROTO`, and `NFT_META_BRI_IIFHWADDR`; setter supports `NFT_META_BRI_BROUTE`; `nft_meta_bridge_set_validate()` restricts some keys to `NF_BR_PRE_ROUTING`.

Dependencies and integration: uses bridge helpers such as `netif_is_bridge_port()`, `netdev_master_upper_dev_get_rcu()`, `br_vlan_enabled()`, `br_vlan_get_pvid_rcu()`, and `br_vlan_get_proto()`; falls back to generic `nft_meta_get_*` / `nft_meta_set_*` for unsupported keys.

Risks: bridge meta keys depend on bridge topology and VLAN filtering state; unsupported or unavailable bridge context forces `NFT_BREAK`; setter writes into `BR_INPUT_SKB_CB(skb)->br_netfilter_broute`, so hook placement matters.

Study notes: this is the nftables-era counterpart to some legacy ebtables-specific concepts, especially `broute` and bridge/VLAN identity exposure.
