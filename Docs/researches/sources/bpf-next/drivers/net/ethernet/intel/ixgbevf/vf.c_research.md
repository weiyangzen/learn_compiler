# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/vf.c

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/vf.c`
Purpose: hardware-facing VF MAC operation implementations, mostly mediated through the mailbox. Handles reset/init/start/stop, MAC/VLAN/multicast programming, API/feature negotiation, link checks, queue queries, and Hyper-V variants.

Important symbols/configuration: `ixgbevf_mac_ops` / `ixgbevf_hv_mac_ops`, `ixgbevf_reset_hw_vf`, `ixgbevf_check_mac_link_vf`, `ixgbevf_set_rar_vf`, `ixgbevf_set_vfta_vf`, `ixgbevf_set_rlpml_vf`, `ixgbevf_update_xcast_mode`, `ixgbevf_negotiate_api_version_vf`, `ixgbevf_negotiate_features_vf`, `ixgbevf_get_queues`, and per-device `ixgbevf_*_info` tables.

Dependencies: `vf.h`, `ixgbevf.h`, mailbox helpers, register macros. Exposed to `ixgbevf_main.c` via `hw->mac.ops`.

Integration role: middle layer translating generic driver intent into PF mailbox messages or Hyper-V config-space behavior. This file is where MAC-type and API-version capability differences are encoded.

Risks: many behaviors are version-gated and can legitimately return `-EOPNOTSUPP`; callers must tolerate that. Link-state logic is subtle because it combines mailbox reset detection, direct `VFLINKS` reads, and CTS mailbox status. Hyper-V implementations are intentionally partial/stubbed for several ops.

Study notes: start from `ixgbevf_reset_hw_vf` and `ixgbevf_negotiate_api_version_vf`; then map each `hw->mac.ops` callback to the driver call sites in `ixgbevf_main.c`.
