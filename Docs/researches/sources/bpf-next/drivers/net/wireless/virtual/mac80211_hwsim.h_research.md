# Research: sources/bpf-next/drivers/net/wireless/virtual/mac80211_hwsim.h

Source group: `group-002919-642886530bad`
Grouped report: `Docs/researches/groups/group-002919-642886530bad_research.md`

## `sources/bpf-next/drivers/net/wireless/virtual/mac80211_hwsim.h`
- Purpose: shared ABI/header for `mac80211_hwsim` userspace/kernel communication, especially wmediumd-style netlink control and virtio frame transport.
- Important symbols: `enum hwsim_commands` defines the generic-netlink command set, `enum hwsim_attrs` defines attribute IDs, and `enum hwsim_tx_control_flags` plus `enum hwsim_tx_rate_flags` define per-frame and per-rate metadata.
- ABI-relevant structs: `struct hwsim_tx_rate` and `struct hwsim_tx_rate_flag` are `__packed`, so layout stability matters for userspace peers. `enum hwsim_rate_info_attributes` mirrors `struct rate_info`-style nested reporting for PMSR results.
- Dependencies/integration: this header is consumed by the driver implementation and any userspace peer that injects frames, reports TX status, or manages radios. The comments explicitly position it as a protocol contract, not just internal declarations.
- Risks: `#define HWSIM_CMD_MAX (_HWSIM_CMD_MAX - 1)` appears to reference `_HWSIM_CMD_MAX`, while the enum defines `__HWSIM_CMD_MAX`; that looks like a typo in an ABI-facing header, even if currently unused.
- Study notes: treat the comments as protocol documentation. The driver’s `hwsim_genl_policy`, `hwsim_ops`, and PMSR parsers are the implementation counterparts for these enums and packed payloads.
