# Research: sources/bpf-next/net/dsa/tag.c

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/tag.c`
- Purpose: DSA tag-driver registry plus the receive-path entrypoint for packets arriving on conduits.
- Important symbols: `dsa_pack_type`, `dsa_switch_rcv`, `dsa_tag_drivers_register/unregister`, `dsa_tag_driver_get_by_name`, `dsa_tag_driver_get_by_id`, `dsa_tag_driver_put`.
- Dependencies/integration: uses packet handler registration on `ETH_P_XDSA`, metadata-dst hardware port mux support, tagger `rcv` callbacks, timestamp deferral via `ds->ops->port_rxtstamp`, GRO cells, and user-netdev helpers.
- Behavior: demuxes packets either by metadata port mux or by tag parser, restores Ethernet context, optionally software-untags VLANs, updates RX stats, and delivers to GRO unless timestamp handling defers completion.
- Risks/study notes: callers must drop module refs via `dsa_tag_driver_put`; receive-path drops packets when no conduit `dsa_ptr` is installed or tag parsing fails; metadata HW port mux bypasses the normal tagger receive callback.
