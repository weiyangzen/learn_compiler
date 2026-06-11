# Research: sources/bpf-next/net/ncsi/ncsi-netlink.c

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/ncsi/ncsi-netlink.c`
- Purpose: generic netlink API for querying NCSI topology/state, forcing package/channel policy, and sending raw commands to the device.
- Important symbols: policy `ncsi_genl_policy`; device lookup `ndp_from_ifindex`; serializers `ncsi_write_channel_info`, `ncsi_write_package_info`; commands `ncsi_pkg_info_nl`, `ncsi_pkg_info_all_nl`, `ncsi_set_interface_nl`, `ncsi_clear_interface_nl`, `ncsi_send_cmd_nl`, `ncsi_set_package_mask_nl`, `ncsi_set_channel_mask_nl`; response/error emitters `ncsi_send_netlink_rsp/timeout/err`; family `ncsi_genl_family`.
- Dependencies/config: relies on `uapi/linux/ncsi.h`, generic netlink APIs, internal package/channel models, and response/request objects from the core NCSI subsystem.
- Integration role: user-space control/inspection plane layered on top of the same management state used internally; policy changes typically trigger `ncsi_reset_dev()` to reconfigure hardware.
- Risks: several `nla_put*` calls ignore return values in serializers, so buffer exhaustion would surface late; raw command send path trusts user-provided binary payload format after only basic length/range checks.
- Study notes: there is a small typo/oddity in `ndp_from_ifindex()` with `struct ncsi_dev;` as a standalone declaration; functionally the file centers on translating between nested netlink attributes and internal package/channel structures.
