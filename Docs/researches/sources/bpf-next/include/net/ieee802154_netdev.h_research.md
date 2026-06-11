# Research: sources/bpf-next/include/net/ieee802154_netdev.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/ieee802154_netdev.h`
- Purpose: interface layer between IEEE 802.15.4 devices and the rest of the kernel, covering frame formats, header encode/decode, MLME, and link-layer security hooks.
- Important symbols: many packed MAC frame structs; `ieee802154_hdr_*` push/pull/peek helpers; address conversion helpers; skb control block `ieee802154_mac_cb`; `ieee802154_llsec_ops` and `ieee802154_mlme_ops`.
- Dependencies/integration: depends on 802.15.4 socket/address/config headers and `net_device->ml_priv` for MLME ops.
- Risks/study notes: heavy endian-specific bitfields and variable header composition mean correctness is serialization-sensitive; multiple helpers temporarily pull/push skb data, so callers must preserve skb state carefully.
