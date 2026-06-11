# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_port.h

Source group: `group-002470-e4a51a0dd486`
Grouped report: `Docs/researches/groups/group-002470-e4a51a0dd486_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_port.h`
- Purpose: declares the firmware command/response payloads, enums, statistics layouts, and public port-control API used by the driver.
- Important symbols: control enums for RX mode, link/port state, speed, link mode, TSO, LEDs; RSS constants `HINIC_RSS_KEY_SIZE`/`HINIC_RSS_INDIR_SIZE`; huge stats structs (`hinic_vport_stats`, `hinic_phy_port_stats`); and all firmware payload structs like `hinic_port_mac_cmd`, `hinic_rss_context_table`, `hinic_pause_config`.
- Dependencies: includes `hinic_dev.h`, so it is part of the main NIC control surface rather than a standalone firmware header.
- Integration role: provides the exact ABI layouts consumed by `hinic_port.c`, `hinic_sriov.c`, and management callback code. Reserved fields and fixed-width types indicate direct firmware compatibility requirements.
- Risks: duplicated `STD_SFP_INFO_MAX_SIZE` define appears twice. Structs are large and numerous with minimal comments, so version drift against firmware is a real risk.
- Study notes: use this as a reference map while reading `hinic_port.c`; most functions there are straightforward fill/send/validate wrappers over these structs.
