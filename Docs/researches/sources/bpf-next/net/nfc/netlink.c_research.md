# Research: sources/bpf-next/net/nfc/netlink.c

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/nfc/netlink.c`
Purpose: Generic netlink control/event plane for NFC devices, targets, LLCP, secure elements, firmware download, DEP link state, and vendor commands. Important symbols: `nfc_genl_family`, `nfc_genl_ops`, attribute policies `nfc_genl_policy`/`nfc_sdp_genl_policy`, dump helpers (`nfc_genl_dump_devices/targets/ses`), event emitters like `nfc_genl_device_added()` and request handlers like `nfc_genl_start_poll()`, `nfc_genl_llc_sdreq()`, `nfc_genl_vendor_cmd()`. Dependencies/integration: sits above core NFC device APIs from `nfc.h` and LLCP helpers from `llcp.h`, uses multicast groups for async notifications, and tracks per-device `poll_req_portid` ownership with cleanup via a netlink notifier on `NETLINK_URELEASE`. Risks/study notes: many handlers rely on device locks plus `genl_data_mutex` for poll ownership; vendor reply helpers stash state in `skb->cb` and depend on `dev->cur_cmd_info`; several event senders ignore multicast return codes after `genlmsg_multicast()`, so delivery is best-effort.
