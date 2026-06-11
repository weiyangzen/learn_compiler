# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/core.h

Source group: `group-002750-4ed49cbbe3e3`
Grouped report: `Docs/researches/groups/group-002750-4ed49cbbe3e3_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/core.h`
- Purpose: central ath6kl driver interface/state header. It defines firmware naming/version constants, runtime state machines, per-vif/per-station/per-device data structures, aggregation state, key material containers, and most exported core entry points.
- Important symbols/configuration: firmware IE/capability enums (`ath6kl_fw_ie_type`, `ath6kl_fw_capability`), hardware/firmware path constants for AR6003/AR6004 revisions, queue/buffer sizing (`ATH6KL_BUFFER_SIZE`, `MAX_COOKIE_NUM`, `ATH6KL_VIF_MAX`), device/vif flags, power states, recovery enums, timeout constants (`WMI_TIMEOUT`, disconnect/listen/bmiss values).
- ABI/protocol-relevant structs: `ath6kl_fw_ie` is a tagged firmware blob element with little-endian header; `ath6kl`, `ath6kl_vif`, `ath6kl_sta`, `ath6kl_cookie`, `target_stats`, `ath6kl_mbox_info`, and aggregation structs are the main in-memory contracts shared across core/HTC/HIF/WMI layers.
- Dependencies: Linux net/cfg80211/firmware APIs plus ath6kl-local protocol headers `htc.h`, `wmi.h`, `bmi.h`, `target.h`. Many fields directly reference HTC endpoint IDs, WMI message structs, and target register layout.
- Integration role: every other file here hangs off `struct ath6kl`; `hif_ops` and `htc_ops` are injected into it, firmware loading parameters live in `ar->hw`, debug/recovery state is embedded, and inline helpers (`ath6kl_priv`, `ath6kl_get_hi_item_addr`) bridge netdev/target address translation into the rest of the stack.
- Risks: very large shared state object with many lock domains (`lock`, `list_lock`, per-vif/per-sta locks, waitqueue/semaphore) makes lifecycle and concurrency bugs easy; firmware capability bits and hardware revision constants are tightly coupled to external blobs; several arrays are fixed-size and revision-sensitive.
- Study notes: map `struct ath6kl` first, then follow the function prototypes into HIF, HTC, WMI, and recovery code. The firmware path/version tables and capability bitmap are the key to understanding hardware-specific behavior.
