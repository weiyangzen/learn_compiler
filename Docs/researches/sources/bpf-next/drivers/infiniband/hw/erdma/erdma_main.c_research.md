# Research: sources/bpf-next/drivers/infiniband/hw/erdma/erdma_main.c

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma_main.c`
This is ERDMA’s top-level PCI and RDMA registration path. Key symbols are netdev pairing via MAC matching (`erdma_enum_and_get_netdev()`), hardware init/reset, MSI-X/common IRQ setup, staged probe/remove (`erdma_probe_dev()`, `erdma_ib_device_add()`), capability discovery in `erdma_dev_attrs_init()`, optional device configuration in `erdma_device_config()`, and the layered `ib_device_ops` tables for iWARP/RoCEv2 plus common verbs. Integration role is orchestration across CM, cmdq, EQ, QP/CQ, and netdev state; notable risks are deferred probe until a matching netdev appears and the two-step `ib_set_device_ops()` layering that readers need to interpret correctly.
