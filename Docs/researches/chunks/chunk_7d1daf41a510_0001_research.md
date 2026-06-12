# Chunk Research: chunk_7d1daf41a510_0001

Source: `sources/linux/include/uapi/linux/nl80211.h`
Line range: 1-5951

## Scope

This chunk is the first 5,951 lines of the public Linux `nl80211` UAPI header. It defines the generic-netlink family name, multicast group names, extensive protocol documentation, the main command and attribute number spaces, and many nested attribute enums/packed structs used by cfg80211/mac80211 and userspace Wi-Fi tooling. There is no executable C control flow in this header; the relevant flow is protocol/state flow encoded by command descriptions, required attributes, nested attributes, feature flags, aliases, and ABI-stable enum ordering.

## APIs and Data Contracts

- Generic netlink family and multicast names: `NL80211_GENL_NAME` is `"nl80211"`, with multicast groups for config, scan, regulatory, MLME, vendor, NAN, and testmode events.
- Global constants in this chunk define EDMG limits, name/capability lengths, supported-rate and regulatory-rule limits, TKIP key offsets, HT/VHT/HE/EHT capability lengths, maximum cipher/AKM suite counts, minimum remain-on-channel time, default scan RSSI threshold, and CQM TX error interval limit.
- `enum nl80211_commands` is the primary command/event ABI. It covers wiphy/interface/key/AP/station/mesh/regulatory/scan/MLME/connect/off-channel/management-frame/powersave/CQM/channel/WoWLAN/scheduled-scan/rekey/TDLS/P2P/radar/protocol-feature/coalesce/channel-switch/vendor/QoS/traffic-stream/OCB/NAN/MLO/EPCS/UHR/NAN-schedule operations. The enum explicitly says not to reorder or insert in the middle because command numbers are ABI.
- `enum nl80211_attrs` is the primary top-level netlink attribute ABI. It covers device identity (`WIPHY`, `IFINDEX`, `WDEV`), interface type/name, MACs, key material, beacon/AP configuration, station information, band/frequency/regulatory data, scan and scheduled-scan configuration/results, MLME frames, connection security, CQM, power settings, TDLS, vendor payloads, NAN, FILS/SAE/OWE offload, SAR, MBSSID, MLO, timestamping, TTLM, EPCS, UHR, incumbent signal detection, and NAN scheduling attributes. It also requires policy updates in `nl80211.c` when new attributes are added.
- Source compatibility aliases map historical names to current enum values, e.g. mesh params to mesh config, action commands to frame commands, beacon aliases to start/stop AP, scan generation to generation, SAE data to auth data, CSA countdown names, frequency/regulatory NO_IR aliases, and TXQ queue/access-category aliases.
- Interface and station data contracts include `enum nl80211_iftype`, `enum nl80211_sta_flags`, `enum nl80211_sta_p2p_ps_status`, and packed `struct nl80211_sta_flag_update` with `mask`/`set` bitmaps.
- Rate and PHY contracts include HE/EHT guard interval, LTF, RU allocation enums, `enum nl80211_rate_info`, VHT/HE/EHT TX-rate bitmap structs, channel-width enums, BSS scan width, bands, and powersave state.
- Statistics and state reporting contracts include station info, BSS parameter info, TID stats, TXQ stats, mesh path flags/info, band attributes, NAN PHY capabilities, WMM rules, frequency attributes, bitrate attributes, regulatory initiator/type/rule attributes/rule flags/DFS regions/user hints, survey info, monitor flags, mesh power/config/setup, BSS attributes/status/use/cannot-use reasons, auth type, key type/default/key attributes, MFP, WPA version bitmap, and TX rate attributes.
- The chunk ends inside the documentation for `enum nl80211_attr_cqm`; the enum body and remaining CQM-related values start after line 5951 and are outside this chunk.

## Protocol and Control Flow

- Station handling flow is interface-specific. AP stations may be associated with VLAN interfaces while logically belonging to the AP. TDLS external setup has a strict lifecycle: create setup station, update it once after TDLS setup with authorization/rate/capability data, enable link, then only remove through TDLS teardown.
- Frame registration/transmission flow lets userspace register per-interface management frame filters. Registrations live until socket close. Interface type changes leave registrations dormant until type changes again. TX requests return cookies and later TX status events.
- Virtual-interface concurrency flow is advertised through supported interface types, software interface types, and interface combinations. Userspace must combine these to determine legal concurrent interfaces/channels.
- Packet coalescing flow buffers matching multicast/broadcast packets until a timeout, buffer limit, or non-matching packet forces a host interrupt.
- WPA/WPA2 4-way handshake, FILS shared-key auth, SAE, VLAN offload, FILS crypto, OWE, and MLO flows are documented as feature-gated offloads. Userspace must provide specific attributes on `CONNECT`, `START_AP`, `SET_PMK`, `SET_PMKSA`, `SET_FILS_AAD`, or MLO-aware commands depending on advertised feature flags.
- Connection flow is represented both as split MLME commands (`AUTHENTICATE`, `ASSOCIATE`, `DEAUTHENTICATE`, `DISASSOCIATE`) and integrated `CONNECT`/`ROAM`/`DISCONNECT`. Several commands are dual-use command/event IDs, so parsers must treat direction and attributes as part of the semantics.
- Scan flow includes immediate scans, scheduled scans, abort/stop notifications, generation counters for consistent dumps, BSS nested attributes, RSSI filtering, relative RSSI, and BSS usability/cannot-use metadata for MLO and 6 GHz power compatibility.
- Regulatory flow includes get/set/request commands, regulatory change and beacon hint events, per-wiphy self-managed domains, frequency attributes, regulatory rule attributes/flags, DFS regions, and user hint types. Regulatory flags and frequency attributes share many semantic aliases.
- NAN flow includes starting/stopping NAN, adding/removing functions by cookie, changing config, match events, next discovery-window notification, cluster joined events, local and peer schedule configuration, deferred schedule completion, ULW update, and channel evacuation.
- MLO flow appears throughout commands and attributes: key operations identify peer MLD address and/or link ID, AP/link commands add/remove links, station link commands add/modify/remove link STAs, external auth uses MLD addresses, management/control-port TX may select links, TTLM maps TIDs to links, and BSS results indicate MLO link usability.

## State and ABI Invariants

- The header is explicitly UAPI/ABI: enum numeric order must not change, new command/attribute values are appended before the internal sentinel, and `*_MAX` is derived from `__*_AFTER_LAST - 1`.
- Many nested enums reserve attribute 0 as invalid and use `*_AFTER_LAST`/`*_MAX` or `NUM_*` sentinels. Bindings should not expose sentinel values as valid wire values.
- Bitmaps use both enum ordinals and explicit `1 << n` flag values. Examples include WPA versions, mesh path flags, BSS use/cannot-use reasons, regulatory rule flags, and supported bands via `BIT(NL80211_BAND_*)` as described in comments.
- 64-bit attributes commonly use explicit padding attributes (`PAD`, BSS pad, station info pad, survey pad, frequency pad) for alignment.
- `struct nl80211_sta_flag_update` is packed and uses `__u32` fields from `<linux/types.h>`, which matters for generated bindings and ABI layout.
- Compatibility defines are part of the source-level API. Some aliases are intentionally self-defining so userspace can use `#ifdef` against symbols added in newer kernels.

## Dependencies

- The only direct include in this chunk is `<linux/types.h>` for fixed-width UAPI integer types such as `__u16` and `__u32`.
- The comments reference cfg80211/mac80211 concepts, `struct wiphy`, `nl80211.c` policy tables, generic netlink, RTM_NEWLINK/IFLA_VLAN_ID, CRDA/wireless-regdb, debugfs, and driver/firmware offload behavior.
- External standards and protocol dependencies include IEEE 802.11 variants (11n/ac/ai/ay/be and related amendments), WPA/WPA2/WPA3, SAE, FILS, OWE, FT, TDLS, DFS regulatory regimes, FCC guidance, Wi-Fi Aware/NAN, EAPOL/802.1X, and IETF RFC 6696.
- Several later enum references are outside this chunk, including extended feature flags, AP SME features, WoWLAN/coalesce/interface-combination definitions, peer measurement details, SAR, MBSSID, wiphy radio attributes, and NAN peer-map attributes.

## Risks and Edge Cases

- ABI break risk is high if a tool renumbers, sorts, deduplicates, or removes enum values. Aliases such as `NL80211_CMD_NEW_BEACON = NL80211_CMD_START_AP` and `NL80211_CMD_ACTION = NL80211_CMD_FRAME` must preserve numeric identity.
- Many attributes are command-specific and direction-specific. A generated schema that treats all top-level attributes as globally valid without command context will over-accept invalid messages and miss required attributes.
- Some values are obsolete, deprecated, reserved, or no longer used but still consume ABI numbers, e.g. old beacon/action aliases, `SET_MGMT_EXTRA_IE`, `BSS_CHAN_WIDTH`, old frequency/regulatory names, and some authentication/BSS status details.
- MLO changes overload older attributes such as `NL80211_ATTR_MAC` with MLD-address semantics in certain commands. Consumers must use the command context and optional `MLO_LINK_ID`/`MLO_LINKS`/`MLD_ADDR` attributes to interpret addresses.
- Width and signedness vary by attribute: comments specify `u8`, `u16`, `u32`, `u64`, `s8`, `s16`, `s32`, mBm, dBm, KHz/MHz, TU, milliseconds, nanoseconds, and binary packed structures. Losing those details can produce incorrect bindings.
- Feature-gated paths require checking `NL80211_ATTR_FEATURE_FLAGS`, `NL80211_ATTR_EXT_FEATURES`, or wiphy capability attributes before using optional offloads. The chunk describes many cases where drivers may reject commands if required capability/material attributes are absent.
- The range ends mid-documentation for CQM attributes. A chunk-local parser should not assume `nl80211_attr_cqm` is fully defined here.

## Unresolved Cross-Chunk References

- `enum nl80211_attr_cqm` begins immediately after this chunk boundary; only its leading documentation is visible here.
- `enum nl80211_feature_flags`, `enum nl80211_ext_feature_index`, AP SME feature flags, WoWLAN triggers, coalesce rules, interface-combination attributes, TDLS operations, scan flags, protocol features, vendor command info, NAN function/schedule subordinate enums, SAR/MBSSID/wiphy-radio/UHR details, and other later nested contracts are referenced but defined after line 5951.
- Kernel-side validation and dispatch are not in this header; comments point to `nl80211.c` policy and cfg80211/mac80211 driver implementations for actual enforcement.
