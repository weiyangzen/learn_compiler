# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/wmi.h

Source group: `group-002752-0e13ad6937cf`
Grouped report: `Docs/researches/groups/group-002752-0e13ad6937cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/wmi.h`
- Purpose: complete WMI/WMIX protocol definition for ath6kl. It declares wire-format structs, command/event IDs, bitfields, enums, thresholds, and the public WMI API used by the rest of the driver.
- Important symbols/configuration: `struct wmi`, `struct wmi_data_hdr`, `struct wmi_cmd_hdr`, `enum wmi_cmd_id`, `enum wmi_event_id`, `enum wmi_sync_flag`, packed command/event payload structs, rate definitions, WoW/P2P/AP-mode structures, and helper accessors like `wmi_data_hdr_get_*()`.
- ABI role: this is the host/firmware contract. The heavy use of `__packed`, little-endian fields, flexible arrays, and fixed command IDs means layout stability matters for interoperability with firmware blobs.
- Dependencies: Linux 802.11 and skbuff types, HTC endpoint definitions, and driver-private types such as `enum ath6kl_crypto_type` / `struct ath6kl_htcap` coming from other headers.
- Risks: protocol density makes this header easy to misuse; many flexible-array messages require exact caller length validation. One visible correctness hazard is `#define P2P_FLAG_HMODEL_REQ (0x00000002)`, which duplicates `P2P_FLAG_MACADDR_REQ` and likely collides semantically in `ath6kl_wmi_p2p_info_event_rx()`.
- Study notes: treat this as the authoritative protocol map. Cross-reference each command/event struct with the corresponding send/receive handler in `wmi.c`; pay attention to packed layout, enum value reuse, and how 32-bit vs 64-bit rate masks are encoded.
