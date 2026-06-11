# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_devlink.c

Source group: `group-002467-95c7af53a447`
Grouped report: `Docs/researches/groups/group-002467-95c7af53a447_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_devlink.c`
Purpose: VF devlink support for firmware-version reporting and devlink reload-based driver reinit.

Important symbols/configuration: `hclgevf_devlink_info_get`, reload callbacks `hclgevf_devlink_reload_down` and `hclgevf_devlink_reload_up`, the `hclgevf_devlink_ops` table, and lifecycle helpers `hclgevf_devlink_init`/`hclgevf_devlink_uninit`.

Dependencies: Linux devlink API, VF core state from `hclgevf_main.h` via the paired header, and NIC client reset-notify callbacks on `hdev->nic_client->ops`.

Integration role: exposes a minimal management plane for the VF. The reload flow maps devlink reinit to the NIC client’s `DOWN/UNINIT` then `INIT/UP` reset notifications under `rtnl_lock`.

Risks: reload is refused during `HCLGEVF_STATE_RST_HANDLING`, but otherwise assumes the NIC client supports the reset-notify sequencing used here. `devlink_register` return value is ignored in init. Only `DEVLINK_RELOAD_ACTION_DRIVER_REINIT` is supported.

Study notes: version formatting extracts four bytes from `fw_version` with HNAE3 bitfield helpers. The init path stores `hdev` in a private wrapper rather than embedding devlink in the main VF struct directly.
