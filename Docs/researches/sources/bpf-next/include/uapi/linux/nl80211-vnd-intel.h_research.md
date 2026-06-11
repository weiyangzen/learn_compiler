# Research: sources/bpf-next/include/uapi/linux/nl80211-vnd-intel.h

Source group: `group-003877-5d620d859ffb`
Grouped report: `Docs/researches/groups/group-003877-5d620d859ffb_research.md`

## `sources/bpf-next/include/uapi/linux/nl80211-vnd-intel.h`
Purpose: Intel-specific nl80211 vendor command header defining the Intel OUI, vendor command IDs, auth-mode constants, and vendor attribute IDs for userspace/kernel Wi-Fi coordination.

Important symbols/configuration:
- `INTEL_OUI` = `0x001735`.
- Vendor commands:
  - `IWL_MVM_VENDOR_CMD_GET_CSME_CONN_INFO`
  - `IWL_MVM_VENDOR_CMD_HOST_GET_OWNERSHIP`
  - `IWL_MVM_VENDOR_CMD_ROAMING_FORBIDDEN_EVENT`
- `enum iwl_vendor_auth_akm_mode` maps auth modes such as open, RSNA, RSNA-PSK, SAE.
- `enum iwl_mvm_vendor_attr` defines sparse attribute IDs for VIF MAC, peer MAC, SSID, station cipher, roaming forbidden flag, auth mode, channel, band, and 6 GHz colocated AP info.

Dependencies:
- No includes; this is constant-only UAPI for vendor nl80211 messages.
- Semantically depends on nl80211 vendor-command plumbing and Intel iwlwifi/iwlmei integration.

Integration role:
- Supports a handoff/ownership flow between host and CSME firmware, especially preserving connectivity when firmware initially owns the device.
- Attribute IDs define the payload schema exchanged between userspace components such as NetworkManager/wpa_supplicant and the kernel driver stack.

Risks:
- Attribute values are sparse and non-sequential; code must not assume dense enums.
- Much of the command behavior is only documented in comments, especially the multi-step ownership-transfer flow.
- Auth mode numeric values are externally meaningful; changing them would break userspace interpretation.
- The event/command split matters: `ROAMING_FORBIDDEN_EVENT` is notification-oriented, not a request.

Study notes:
- The long comment on `HOST_GET_OWNERSHIP` is the key integration narrative; it explains why userspace needs CSME connection info and scan suppression.
- `NUM_*` / `MAX_*` follow the standard netlink attribute pattern even though the actual IDs are sparse.
