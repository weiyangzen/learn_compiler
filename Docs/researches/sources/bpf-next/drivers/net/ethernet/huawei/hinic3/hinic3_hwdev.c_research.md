# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hwdev.c

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hwdev.c`
Coordinates full hardware-device bring-up and teardown: AEQs, CEQs, mailbox, PF-to-mgmt channel, cmdqs, feature negotiation, DMA attributes, periodic time sync, and shutdown stop handling. Important routines are `hinic3_init_hwdev`, `hinic3_init_comm_ch`, `dma_attr_table_init`, `hinic3_free_hwdev`, and `hinic3_set_api_stop`; it depends on nearly every lower-level subsystem. Its integration role is the central lifecycle manager behind PCI probe and auxiliary device creation. Risks include fragile init-state ordering, feature/state cleanup across many failure labels, and synchronization around `func_state`/`channel_lock`; study note: read this as the control-flow spine of the driver.
