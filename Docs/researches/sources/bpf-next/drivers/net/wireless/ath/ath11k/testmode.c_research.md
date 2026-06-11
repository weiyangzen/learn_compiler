# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/testmode.c

Source group: `group-002736-8d8a120c7456`
Grouped report: `Docs/researches/groups/group-002736-8d8a120c7456_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/testmode.c`
Purpose: nl80211 testmode support for ath11k, including version reporting, raw WMI command injection, FTM-mode startup, and segmented/unsegmented firmware event forwarding to userspace.

- Important symbols/config:
  - `ath11k_tm_policy` defines accepted netlink attrs: command, binary data, WMI command id, and version fields.
  - `ath11k_tm_get_ar()` finds the radio currently in `ATH11K_STATE_FTM`.
  - `ath11k_tm_wmi_event_unsegmented()` forwards plain WMI events as testmode events.
  - `ath11k_tm_process_event()` reassembles segmented FTM event payloads into `ab->testmode.eventdata`, keyed by segment sequence info in `wmi_ftm_seg_hdr`.
  - `ath11k_tm_wmi_event_segmented()` TLV-parses firmware payloads before reassembly.
  - Command handlers:
    - `ath11k_tm_cmd_get_version()`
    - `ath11k_tm_cmd_testmode_start()`
    - `ath11k_tm_cmd_wmi()` for direct WMI injection, with pdev/vdev id patching based on TLV tag and firmware mode
    - `ath11k_tm_cmd_wmi_ftm()` for segmented UTF/FTM WMI transport using `WMI_PDEV_UTF_CMDID`
  - `ath11k_tm_cmd()` is the netlink dispatch entrypoint.
- Dependencies:
  - cfg80211 testmode skb helpers, netlink/NLA parsing, WMI command transport, testmode-specific structs from `../testmode_i.h`, and driver state in `core.h`.
- Integration role:
  - Acts as a privileged diagnostic/control path between userspace tools and firmware.
  - Bridges both directions: userspace command injection and firmware event extraction/reassembly.
  - Uses `ar->state == ATH11K_STATE_FTM` as the gating condition for test firmware mode.
- Risks:
  - Reassembly tracks `expected_seq` and `data_pos`, but visible code does not verify incoming `current_seq` matches `expected_seq`; out-of-order or missing segments could corrupt aggregation.
  - `ath11k_tm_cmd_wmi()` rewrites ids inside caller-provided binary TLV payloads; malformed payloads or unexpected tags can break commands silently.
  - `ath11k_tm_cmd_testmode_start()` allocates `ab->testmode.eventdata` but visible code does not show corresponding free here; lifetime is elsewhere.
  - Event buffer bounds are checked, but the logic trusts firmware-supplied segment metadata heavily.
- Study notes:
  - Read this alongside `testmode_i.h` and WMI TLV definitions for full message format context.
  - There are two distinct modes: generic testmode WMI passthrough and segmented FTM/UTF transport.
