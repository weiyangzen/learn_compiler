# Research: sources/bpf-next/net/ethtool/linkinfo.c

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/linkinfo.c`
- Purpose: generic-netlink GET/SET handler for link identity fields from `ethtool_link_settings`: port type, PHY address, MDIX, and transceiver.
- Important symbols: `linkinfo_prepare_data()` retrieves `ethtool_link_ksettings`; `linkinfo_fill_reply()` serializes selected `base` fields; `ethnl_set_linkinfo()` updates mutable fields via `ethnl_update_u8()` and calls `set_link_ksettings()`.
- Dependencies: `common.h`, `netlink.h`, unified `ethnl_request_ops`, and the core helper `__ethtool_get_link_ksettings()` from `ioctl.c`.
- Integration role: netlink analogue of a small subset of legacy link setting operations, registered via `ethnl_linkinfo_request_ops` and producing `ETHTOOL_MSG_LINKINFO_NTF` notifications on change.
- Risks: only exposes a subset of `ethtool_link_settings`; unsupported drivers fail early if either get/set op is missing. Error reporting relies on extack strings, so callers get better diagnostics than ioctl.
- Study notes: useful minimal example of the ethnl request pattern: define policy, prepare reply data, compute size, fill skb, then optional set validation and mutation.
