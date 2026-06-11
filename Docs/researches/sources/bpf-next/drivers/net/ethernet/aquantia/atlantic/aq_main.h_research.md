# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_main.h

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_main.h`
- Purpose: small public header for the main netdev layer.
- Important symbols: `DECLARE_STATIC_KEY_FALSE(aq_xdp_locking_key)`, `aq_ndev_schedule_work`, `aq_ndev_alloc`, `aq_ndev_open`, `aq_ndev_close`.
- Integration role: exposes the top-level netdev entry points to the PCI and NIC layers.
- Study notes: intentionally thin; most policy lives in `aq_main.c` and the lower `aq_nic` layer.
