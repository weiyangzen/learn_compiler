# Chunk Research: chunk_0e58840169ec_0002

Source path: `sources/linux/include/uapi/linux/nl80211.h`  
Line range: 5952-8803

## Scope

This chunk is the final slice of the public Linux `nl80211` UAPI header. It contains netlink ABI declarations only: enums, small packed structs, constants, compatibility aliases, and documentation for attributes exchanged between kernel cfg80211/mac80211/driver code and userspace wireless tooling. There are no functions, inline helpers, storage definitions, loops, or executable branches in this range.

The range starts inside the comment for `enum nl80211_attr_cqm`, continues through connection quality monitoring, TX power/rate and per-TID configuration, packet patterns, WoWLAN, TCP wake, packet coalescing, interface-combination capabilities, mesh peer state, GTK rekey offload, hidden SSID, WME/PMKSA/TDLS/AP-SME features, legacy and extended feature flags, scan flags, DFS/radar state, vendor command descriptors, scheduled scan plans, BSS selection, NAN, external authentication, FTM/PMSR, HE/6 GHz/AP features, SAR, MBSSID/EMA, per-radio capabilities, S1G short beacon data, NAN capabilities, and the file closing `#endif`.

## APIs And ABI Surface

The exported surface is the numeric `NL80211_*` namespace consumed as generic netlink command attributes, nested attributes, feature bitmaps, reason/status codes, and packed payload structs.

Major visible API groups:

- CQM and link quality: `enum nl80211_attr_cqm`, `enum nl80211_cqm_rssi_threshold_event`, RSSI threshold/list events, packet loss, TX error rate/packet/interval thresholds, beacon loss, and RSSI level reporting.
- TX configuration: `enum nl80211_tx_power_setting`, `enum nl80211_tid_config`, `enum nl80211_tx_rate_setting`, and `enum nl80211_tid_config_attr` for per-vif/per-peer TID overrides, TID bitmasks, noack, retry counts, A-MPDU, RTS/CTS, A-MSDU, and TX-rate mask integration through `NL80211_ATTR_TX_RATES`.
- Packet pattern matching: `enum nl80211_packet_pattern_attr` and `struct nl80211_pattern_support`, plus backward-compatible WoWLAN aliases. These define mask/pattern/offset format and advertise pattern-count and length limits.
- WoWLAN: `enum nl80211_wowlan_triggers`, TCP wake documentation, `struct nl80211_wowlan_tcp_data_seq`, `struct nl80211_wowlan_tcp_data_token`, `struct nl80211_wowlan_tcp_data_token_feature`, and `enum nl80211_wowlan_tcp_attrs`. These cover wake triggers, wake reason reporting, TCP keepalive/wake payload matching, GTK rekey support/failure, net-detect wake, and wake packet reporting.
- Coalescing and interface capabilities: `struct nl80211_coalesce_rule_support`, `enum nl80211_attr_coalesce_rule`, `enum nl80211_coalesce_condition`, `enum nl80211_iface_limit_attrs`, and `enum nl80211_if_combination_attrs`.
- Mesh and security offload: `enum nl80211_plink_state`, `enum nl80211_plink_action`, GTK rekey key-size constants, `enum nl80211_rekey_data`, hidden SSID modes, station WME attributes, PMKSA candidate attributes, TDLS operation values, and AP SME feature bits.
- Feature advertisement: `enum nl80211_feature_flags` exposes a 32-bit feature bitmap; `enum nl80211_ext_feature_index` exposes a larger indexed extended-feature bitmap for capabilities such as VHT IBSS, RRM, scan dwell, FILS, SAE/OWE offload, randomized transmit addresses, DFS offload, control-port-over-nl80211, ACK signal reporting, AQL, beacon protection, 6 GHz scan frequency in kHz, OCV, FILS discovery, unsolicited probe response, secure ranging/NAN, puncturing, DFS concurrent operation, EHT beacon rates, EPPKE, association-frame encryption, and IEEE 802.1X authentication.
- Scan, connection, and DFS controls: probe response offload protocol bitmap, connection failure and timeout reasons, `enum nl80211_scan_flags`, ACL policy, SMPS mode, radar events, DFS channel state, protocol feature flags, critical protocol IDs and duration, RX management flags, and TDLS peer capability bits.
- Vendor and scheduled-scan/BSS selection payloads: `NL80211_VENDOR_ID_IS_LINUX`, `struct nl80211_vendor_cmd_info`, `enum nl80211_sched_scan_plan`, `struct nl80211_bss_select_rssi_adjust`, and `enum nl80211_bss_select_attr`.
- NAN: function type/publish type/termination reason constants, service/filter length constants, `enum nl80211_nan_func_attributes`, SRF attributes, match attributes, band configuration attributes, NAN configuration attributes, NAN capabilities, and NAN peer schedule map attributes.
- Authentication and location/ranging: external authentication action values, FTM responder attributes/statistics, preamble types, peer measurement types/status, generic PMSR request/response/peer/top-level attributes, FTM capabilities, FTM request attributes, FTM failure reasons, and FTM response attributes.
- HE/EHT/AP-era configuration: OBSS PD attributes, BSS color attributes, interface-type AKM attributes, FILS discovery attributes and template minimum length, unsolicited broadcast probe response attributes, SAE PWE mechanisms, SAR type/spec attributes, MBSSID/EMA config attributes, AP settings flags, per-radio attributes/frequency ranges, and S1G short beacon attributes.

The visible structs are ABI payload layouts:

- `struct nl80211_pattern_support` is packed and carries maximum patterns, minimum/maximum pattern length, and maximum packet offset.
- `struct nl80211_wowlan_tcp_data_seq` carries TCP keepalive payload sequence start, offset, and length.
- `struct nl80211_wowlan_tcp_data_token` has a flexible token stream after offset/length fields.
- `struct nl80211_wowlan_tcp_data_token_feature` advertises min/max token length and token buffer size.
- `struct nl80211_coalesce_rule_support` is packed and nests `struct nl80211_pattern_support`.
- `struct nl80211_vendor_cmd_info` identifies vendor command OUI/Linux vendor ID and subcommand.
- `struct nl80211_bss_select_rssi_adjust` is packed and carries band plus signed RSSI delta.

## Control Flow

This chunk has no direct runtime control flow. The operational flow is generic-netlink schema flow:

1. Kernel cfg80211/mac80211/driver code advertises capabilities using feature flags, extended-feature indices, nested capability attributes, and packed structs from this range.
2. Userspace builds requests for commands declared elsewhere in the same header, using these enum values as attribute IDs, bit flags, policy choices, and nested attribute keys.
3. Kernel policy/command handlers validate combinations, sizes, units, and mutual exclusions, then update driver/device state or return events.
4. Drivers and cfg80211 report asynchronous events back to userspace using the same numeric ABI for wake reasons, scan results, radar/DFS events, FTM/PMSR results, NAN matches, connection failures, and timeout reasons.

Several implied workflows are documented in comments:

- WoWLAN TCP wake config establishes a TCP connection while suspended, sends periodic payloads, optionally injects a payload sequence number and token, and wakes the host on matching incoming payload, connection loss, setup failure, or token exhaustion.
- Packet pattern matching is performed on unpacked 802.3/MSDU-style frames, not raw 802.11 frames, and uses little-endian-like mask bit ordering.
- Interface combinations express constraints as nested interface-type limits plus max interfaces, channel count, beacon-interval matching or minimum GCD, and radar-detection width/region support.
- Scan flags alter request behavior for priority, cache flush, AP-mode scanning, MAC/SN randomization, FILS/OCE behavior, scan accuracy/power/span tradeoffs, frequency reporting in kHz, and collocated 6 GHz scanning.
- NAN configuration separates cluster/global config, band-specific config, function definitions, SRF/match filters, userspace discovery engine capability, and schedule maps.
- PMSR/FTM flows nest peers, per-type request data, per-type response data, status/failure reasons, partial/final response semantics, and optional AP TSF/host timestamps.
- SAR SET operations overwrite previous SAR settings; userspace may set a subset of advertised ranges but must set at least one range and must not duplicate a range in one operation.
- MBSSID/EMA setup requires userspace to coordinate transmitted and non-transmitted profile indices, interface indices, optional link IDs for MLD cases, and driver-advertised capability limits.

## State And Invariants

- The chunk defines no mutable local C state. It defines state vocabulary shared by kernel, drivers, and userspace over the nl80211 ABI.
- Numeric enum values are ABI-stable. Comments such as "keep last", `*_MAX`, `NUM_*`, `__*_AFTER_LAST`, and obsolete/reserved entries indicate append-only behavior and validation sentinels.
- Many enum families are generic netlink nested attribute IDs. Attribute number 0 is usually invalid/reserved, and the last/max sentinels are not request payload values.
- Bitmap enums use explicit bit positions for feature, scan, capability, publish-type, AP settings, RX management, TDLS peer, and probe-response offload flags. Renumbering or reusing reserved bits would break userspace.
- Several declarations encode type and unit contracts in comments: RSSI in dB/dBm-like units depending on context, TX power in mBm elsewhere, scan intervals in seconds or TUs, SAR power in 0.25 dBm units, SAR frequency edges in kHz, FTM RTT in picoseconds, FTM distance in millimeters, host time in `CLOCK_BOOTTIME` nanoseconds, AP TSF in microseconds, and NAN channel/frequency parameters in MHz or microseconds as documented.
- Packed structs and flexible-array payloads are cross-boundary ABI. Padding, alignment, endian assumptions, and exact field widths matter.
- Some capability entries are aliases or reserved for compatibility: WoWLAN packet pattern aliases map to generic packet pattern definitions, `NL80211_EXT_FEATURE_DATA_ACK_SIGNAL_SUPPORT` aliases ACK signal support, `NL80211_FEATURE_P2P_DEVICE_NEEDS_CHANNEL` is retained only to reserve its bit, and scheduled-scan band-specific RSSI threshold is obsolete.
- Validation constraints are documented but not enforced here: mutually exclusive scan accuracy/span/power flags, mutually exclusive NAN SRF bloom-filter vs MAC-address list, exactly one BSS select attribute, last scheduled-scan plan running indefinitely, FTM trigger-based vs non-trigger-based exclusivity, PWE mechanism selection, SAR non-duplicate ranges, MBSSID index uniqueness, and userspace discovery-engine restrictions on NAN commands.

## Dependencies

- Earlier parts of `nl80211.h` define the include guard, includes for UAPI integer types, top-level nl80211 commands and attributes referenced here, and related enums such as `nl80211_band`, `nl80211_iftype`, `nl80211_chan_width`, `nl80211_rate_info`, MFP values, and scan/scheduled-scan command contexts.
- This chunk depends on Linux UAPI integer typedefs such as `__u8`, `__s8`, `__u16`, `__u32`, `__s32`, `__u64`, and `__s64`, provided by headers included earlier in the file.
- Runtime meaning depends on cfg80211/mac80211 netlink policies and handlers outside this header. The header names attribute IDs and documents contracts; actual validation, state transitions, driver callbacks, and event emission live in kernel implementation files.
- Userspace consumers include wireless daemons and tools that include this header or generated copies of it, such as supplicants, network managers, AP daemons, scan/ranging tools, and vendor command tooling.
- Many attributes are meaningful only with commands and top-level attributes declared outside this chunk, including `NL80211_CMD_SET_TID_CONFIG`, `NL80211_CMD_GET_WIPHY`, `NL80211_CMD_START_SCHED_SCAN`, `NL80211_CMD_TRIGGER_SCAN`, `NL80211_CMD_CONNECT`, `NL80211_CMD_START_AP`, `NL80211_CMD_SET_SAR_SPEC`, NAN commands, FTM/PMSR commands, and vendor commands.
- Wireless standard dependencies are embedded in comments: IEEE 802.11, 802.11ai FILS, 802.11ax/6 GHz behavior, 802.11bi association/authentication features, Wi-Fi Aware/NAN, WPA3 SAE/OWE, DFS regulatory behavior, FTM ranging, and MFP/RSN concepts.

## Risks

- This is UAPI. Numeric changes, removals, or reordering can break existing compiled userspace even if the kernel still builds.
- Comments carry much of the contract. A code generator or parser that reads only enum names will miss type, unit, exclusivity, optional/mandatory, capability-vs-request, and report-only distinctions.
- Attribute IDs are untyped integers at compile time. Supplying a valid ID in the wrong nesting level, command, or capability context can compile but fail policy validation or be misinterpreted.
- Packed structs require ABI-preserving layout. Removing `__attribute__((packed))`, changing field order, or changing field width would change netlink binary payload interpretation.
- Feature-bit and extended-feature checks are security and correctness gates. Userspace that uses scan randomization, SAE/OWE offload, key replacement, control-port-over-nl80211, beacon protection, DFS offload, FILS crypto offload, SAR, MBSSID/EMA, or NAN features without checking capabilities can trigger unsupported behavior.
- Some comments describe security-sensitive behavior: PTK rekey support prevents plaintext leakage or connection freeze, beacon protection key indexes, control-port preauth handling, external authentication, SAE PWE selection, OWE/SAE/FILS offloads, association-frame encryption, and IEEE 802.1X authentication.
- Several fields have "for reporting only" or "not a real trigger" semantics. Treating report-only WoWLAN wake fields or support-advertisement fields as settable request attributes would be invalid.
- Obsolete, reserved, and alias values must remain visible for ABI compatibility. Cleanup that removes them or compacts numbering would corrupt ABI.
- The file ends in this chunk, so any malformed addition near the final sentinel comments or closing guard can affect all users of `nl80211.h`.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the `enum nl80211_attr_cqm` documentation; the preceding comment lines and earlier CQM context are in the previous chunk.
- Top-level command and attribute definitions referenced throughout this range are outside this chunk, including the command IDs that select when each nested attribute family is valid.
- Earlier enum definitions such as `nl80211_band`, `nl80211_chan_width`, `nl80211_rate_info`, interface types, MFP values, and scan/net-detect attributes are needed to resolve many documented cross-references.
- Kernel-side validators and handlers are outside this header, so this chunk cannot confirm exact netlink policy arrays, permitted command contexts, privilege checks, or driver callback paths for each attribute.
- Userspace behavior and compatibility expectations are outside this file. A merged report should connect these constants to common nl80211 consumers and to kernel cfg80211/mac80211 implementation files.
- There is no next chunk after line 8803 because this range includes the closing `#endif`, but semantic closure still depends on earlier chunks that define the rest of the file.
