# Research: sources/bpf-next/drivers/infiniband/hw/mana/device.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/device.c`
- Purpose: is the MANA RDMA driver entrypoint, wiring IB ops, probing auxiliary devices, creating RNIC/Ethernet mode instances, and registering/unregistering with RDMA core.
- Key symbols/deps: `mana_ib_dev_ops`, optional stats/DM op tables, `mana_ib_probe/remove`, `mana_ib_netdev_event`; depends on auxiliary bus, netdevice association, EQ/RNIC adapter setup, MAC programming, and `dma_pool_create`.
- Risks/study notes: probe has multi-stage rollback with RNIC-vs-ETH branches; MACs added during multi-port RNIC setup are not visibly removed on partial failure in this file; notifier path only handles `NETDEV_CHANGEUPPER`.
