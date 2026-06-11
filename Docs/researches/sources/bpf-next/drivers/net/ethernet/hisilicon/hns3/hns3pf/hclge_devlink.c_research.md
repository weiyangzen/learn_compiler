# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_devlink.c

Source group: `group-002466-8243ecbb5601`
Grouped report: `Docs/researches/groups/group-002466-8243ecbb5601_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_devlink.c`
- Purpose: devlink integration for reporting firmware versions and supporting driver reinit reload.
- Important symbols: `hclge_devlink_info_get()` publishes generic FW version and, on newer hardware, SCC firmware version via `hclge_devlink_scc_info_get()`; `hclge_devlink_reload_down()`/`_up()` map `DEVLINK_RELOAD_ACTION_DRIVER_REINIT` onto NIC client reset notifications.
- Dependencies: kernel `devlink` API plus `hclge_devlink.h`; uses `hclge_query_scc_version()`, firmware version bit extraction macros from `hnae3`, NIC client ops, and RTNL locking.
- Integration role: connects HNS3 PF lifecycle to standard devlink management surfaces. Reload is implemented as client down/uninit and init/up, not full PCI reset.
- Risks: reload path refuses operation if reset handling is already active, but otherwise assumes `nic_client` and its `reset_notify` callbacks are present and consistent. Unsupported reload actions return `-EOPNOTSUPP`.
- Study notes: the file is small; the main design choice is using the existing client notification model instead of bespoke reload logic.
