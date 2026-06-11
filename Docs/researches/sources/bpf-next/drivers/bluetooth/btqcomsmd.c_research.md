# Research: sources/bpf-next/drivers/bluetooth/btqcomsmd.c

Source group: `group-001073-da25850831eb`
Grouped report: `Docs/researches/groups/group-001073-da25850831eb_research.md`

## `sources/bpf-next/drivers/bluetooth/btqcomsmd.c`
- Purpose: Qualcomm Bluetooth HCI transport over QCOM WCNSS RPMSG/SMD channels.
- Important symbols/configuration: `struct btqcomsmd` holds one HCI device plus separate ACL and command RPMSG endpoints; `btqcomsmd_acl_callback()` and `btqcomsmd_cmd_callback()` convert incoming channel data into HCI ACL/event skb traffic.
- Data path: `btqcomsmd_send()` routes `HCI_ACLDATA_PKT` to the ACL endpoint and `HCI_COMMAND_PKT` to the command endpoint, updates stats, and frees skb on success.
- Setup/integration role: `btqcomsmd_probe()` opens WCNSS channels named `"APPS_RIVA_BT_ACL"` and `"APPS_RIVA_BT_CMD"`, registers an `hci_dev` on `HCI_SMD`, and uses shared QCA helpers for setup and BD address programming; `btqcomsmd_setup()` only issues HCI reset and marks BD address as non-persistent.
- Dependencies: RPMSG, Qualcomm WCNSS channel helpers, platform driver/DT matching, HCI core, and `btqca.h`.
- Risks: transport is minimal and assumes the remote side already encapsulates proper HCI payloads; `btqcomsmd_set_bdaddr()` needs an explicit sleep after `qca_set_bdaddr_rome()` because firmware becomes temporarily unresponsive.
- Study notes: this is a thin transport shim, not a firmware loader. Most chipset-specific behavior is delegated to shared QCA helpers or the remote subsystem.
