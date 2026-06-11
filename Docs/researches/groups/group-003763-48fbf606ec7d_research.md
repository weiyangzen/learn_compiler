## `sources/bpf-next/include/linux/i3c/master.h`
- Purpose: core public header for Linux I3C master controllers; defines bus/device descriptors, IBI plumbing, controller ops, bus timing/mode constants, and helper APIs used by both the I3C core and host controller drivers.
- Important symbols/config: `struct i3c_bus`, `struct i3c_master_controller`, `struct i3c_dev_desc`, `struct i2c_dev_desc`, `struct i3c_device_ibi_info`, `struct i3c_master_controller_ops`; address constants (`I3C_BROADCAST_ADDR`, `I3C_HOT_JOIN_ADDR`), timing/rate constants, bus modes, address-slot state machine, iteration macros, DMA helper wrapper `struct i3c_dma`.
- Dependencies: pulls in bitops, I2C, I3C CCC/device headers, locks/workqueues, and device-model types; many APIs depend on `struct i3c_xfer`, `struct i3c_ccc_cmd`, `struct i3c_ibi_setup`, and Linux DMA/workqueue primitives defined elsewhere.
- Integration role: this is the contract layer between generic I3C core logic and concrete master drivers; the ops table defines mandatory hooks for bus bring-up, DAA, CCC, I3C/I2C transfers, and optional hooks for IBI/hotjoin/speed control.
- Risks: concurrency is central here (`rw_semaphore` bus lock, `mutex` for IBI state, atomic pending IBI count); incorrect address-slot bookkeeping or bad `reattach_i3c_dev()` handling can corrupt dynamic-address tracking; IBI enable/disable/free ordering is explicitly constrained.
- Study notes: trace the lifecycle around `i3c_master_register()`, `bus_init`, `do_daa`, `i3c_master_add_i3c_dev_locked()`, and IBI request/queue/recycle helpers; note the split between internal descriptors and exposed `struct i3c_device`.

## `sources/bpf-next/include/linux/i8042.h`
- Purpose: small public interface for the i8042 keyboard/mouse controller layer.
- Important symbols/config: command constants (`I8042_CMD_*`), status/control bit definitions (`I8042_STR_*`, `I8042_CTR_*`), and filter callback typedef `i8042_filter_t`.
- Dependencies: only needs errno/types plus forward `struct serio`; behavior is compile-time gated by `CONFIG_SERIO_I8042` / `_MODULE`.
- Integration role: consumers can lock the chip, issue commands, and install/remove interrupt-context input filters without depending on the controller implementation details.
- Risks: when i8042 support is not built, stubs return `-ENODEV`; callers must handle that path. Filter callbacks run in interrupt context and must stay minimal/non-sleeping.
- Study notes: the encoded command values imply read/write/data-port semantics; this header is an ABI boundary for platform code that needs keyboard controller mediation.

## `sources/bpf-next/include/linux/i8253.h`
- Purpose: declarations for legacy PIT/i8253 timer support.
- Important symbols/config: port addresses (`PIT_MODE`, `PIT_CH0`, `PIT_CH2`), computed latch constant `PIT_LATCH`, exported lock and clockevent declarations, plus setup/init/disable functions.
- Dependencies: `HZ`, `PIT_TICK_RATE`, spinlock, and clock/timex infrastructure from included headers.
- Integration role: arch/time code uses this as the shared declaration point for PIT-backed clockevent initialization and global serialization via `i8253_lock`.
- Risks: `PIT_LATCH` depends on global timing configuration; misuse of the global raw spinlock or mixed access to PIT registers can break timekeeping.
- Study notes: this header is intentionally thin; the interesting logic is in the implementation that programs channel/mode registers and exposes the `clock_event_device`.

## `sources/bpf-next/include/linux/i8254.h`
- Purpose: regmap-oriented registration interface for i8254 counters.
- Important symbols/config: `struct i8254_regmap_config` and `devm_i8254_regmap_register()`.
- Dependencies: forward declarations only for `struct device` and `struct regmap`; assumes regmap-backed hardware access.
- Integration role: lets drivers bind an i8254-compatible block into a generic managed registration path instead of open-coding the timer/counter abstraction.
- Risks: all behavior is hidden behind the implementation; callers need a correctly configured `regmap` and parent device lifetime.
- Study notes: this is a narrow adapter header; inspect the matching implementation to learn what callbacks or subsystems are registered.

## `sources/bpf-next/include/linux/icmp.h`
- Purpose: internal ICMPv4 helper/header layer on top of UAPI ICMP definitions.
- Important symbols/config: `icmp_hdr()`, `icmp_is_err()`, RFC 4884 helpers/constants, interface-information object definitions, and `struct icmp_ext_iio_name_subobj`.
- Dependencies: `sk_buff` transport-header access, UAPI `icmp.h`, and extended error queue types.
- Integration role: networking code uses this for cheap header access, error-type classification, and parsing/constructing ICMP extensions.
- Risks: `icmp_hdr()` trusts transport-header placement; callers must ensure `skb` parsing state is valid. `icmp_is_err()` is a strict switch and only covers classic error message types.
- Study notes: RFC 4884/5837 support here is additive metadata handling, not full protocol logic; pair this with the ICMP send/error paths in IPv4 code.

## `sources/bpf-next/include/linux/icmpv6.h`
- Purpose: internal ICMPv6 helper/API header, including send helpers and error classification.
- Important symbols/config: `icmp6_hdr()`, `icmpv6_send()`, `icmpv6_ndo_send()`, `icmpv6_flow_init()`, `icmpv6_param_prob()`, `icmpv6_is_err()`, plus init/cleanup/error-convert declarations.
- Dependencies: IPv6 skb metadata (`IP6CB` / `inet6_skb_parm`), `struct sk_buff`, `struct in6_addr`, `struct flowi6`, and compile-time `CONFIG_IPV6` / `CONFIG_NF_NAT`.
- Integration role: provides the common API surface that IPv6 stack code and some netdevice/NAT paths use to generate ICMPv6 control traffic.
- Risks: most helpers compile to no-ops when IPv6 is disabled, so feature code must tolerate silent stubs. Like IPv4, header access assumes transport-header correctness.
- Study notes: the `ndo_send` split shows a NAT-aware path vs. a fallback local parameter block; error classification is intentionally limited to destination-unreachable/too-big/time-exceeded/param-problem.

## `sources/bpf-next/include/linux/idle_inject.h`
- Purpose: public API for registering and controlling CPU idle-injection devices.
- Important symbols/config: opaque `struct idle_inject_device`; register/unregister/start/stop calls; duration getters/setters; latency setter; optional `update()` callback via `idle_inject_register_full()`.
- Dependencies: `struct cpumask` and a boolean callback, but the header keeps implementation details private.
- Integration role: used by thermal/power-management style code that needs to force periodic idle residency on a CPU set.
- Risks: lifecycle ordering matters (`register` before `start`, `stop`/`unregister` cleanup); semantics of `update()` are not visible here, so consumers must follow implementation-side expectations.
- Study notes: this is an opaque control API; the most important thing to inspect next is how run/idle durations interact with latency constraints in the implementation.

## `sources/bpf-next/include/linux/idr.h`
- Purpose: full in-kernel IDR/IDA allocation API for mapping small integer IDs to pointers (`idr`) or just allocating IDs (`ida`).
- Important symbols/config: `struct idr`, `struct ida`, init macros (`IDR_INIT`, `DEFINE_IDR`, `IDA_INIT`, `DEFINE_IDA`), lock wrappers, allocation/removal/find iteration APIs, cyclic cursor helpers, cleanup-class helper `idr_alloc`, and `idr_for_each_*` traversal macros.
- Dependencies: built on radix tree / xarray internals, GFP allocation flags, per-CPU preload state, RCU rules, and cleanup helpers.
- Integration role: foundational generic allocator used across subsystems needing sparse integer namespaces without fixed-size tables.
- Risks: synchronization rules are easy to misuse: lockless `idr_find()` requires RCU and independent object lifetime management; preload sections must be ended with `idr_preload_end()`; callers must free IDs on error paths.
- Study notes: understand the distinction between `idr` (ID->pointer map) and `ida` (ID allocator only); `IDR_RT_MARKER` and `IDR_FREE` show how free-space tracking piggybacks on radix-tree tags.

## `sources/bpf-next/include/linux/ieee80211-eht.h`
- Purpose: 802.11be EHT definitions and size/parsing helpers for capability, operation, multi-link, TTLM, and related action elements.
- Important symbols/config: packed element structs (`ieee80211_eht_cap_elem*`, `ieee80211_eht_operation*`, `ieee80211_multi_link_elem`, `ieee80211_mle_per_sta_profile`), large capability bitmask sets, protected action enums, and inline validators/parsers such as `ieee80211_eht_capa_size_ok()`, `ieee80211_mle_size_ok()`, `ieee80211_tid_to_link_map_size_ok()`, and EML timing conversion helpers.
- Dependencies: depends directly on HE definitions (`linux/ieee80211-he.h`), generic bit helpers like `u16_get_bits()`, unaligned access helpers, Ethernet address sizes, and element-iteration infrastructure like `for_each_element`.
- Integration role: mac80211/cfg80211 parsing code uses this header to validate variable-length EHT/MLD IEs before field extraction; helpers encode spec layout rules so drivers/parsers avoid duplicating offset math.
- Risks: many accessors assume prior validation and correct element type; using them without `*_size_ok()` / `*_type_ok()` is unsafe. Offset math is presence-bit driven and easy to desynchronize if spec revisions change layouts.
- Study notes: the file is split between raw spec constants and defensive parsers. Follow `ieee80211_eht_mcs_nss_size()`, PPE-size logic, and multi-link common-field walking to understand how variable IE lengths are derived.

## `sources/bpf-next/include/linux/ieee80211-he.h`
- Purpose: 802.11ax HE definitions for TWT, HE capability/operation elements, spatial reuse, MU EDCA, 6 GHz operation, TPE, and related size helpers.
- Important symbols/config: `struct ieee80211_he_cap_elem`, `ieee80211_he_mcs_nss_supp`, `ieee80211_he_operation`, `ieee80211_he_6ghz_oper`, `ieee80211_tx_pwr_env`; dense HE MAC/PHY capability masks; inline size/validation helpers for HE caps, PPE thresholds, HE operation, HE SPR, and TPE.
- Dependencies: `linux/types.h`, `if_ether.h`, and common bit/unaligned helpers from the wider kernel environment; some enums/macros reuse HT/VHT concepts.
- Integration role: core Wi-Fi stack code relies on these fixed layouts and helper routines when parsing/constructing HE information elements and deriving supported bandwidth/MCS/TPE semantics.
- Risks: several helpers assume minimum caller-side validation or include element-extension-ID length in a non-obvious way (`ieee80211_he_oper_size()`, `ieee80211_he_spr_size()` add one byte for ext ID). Incorrect interpretation of capability bits can mis-size variable fields.
- Study notes: compare this with EHT: HE helpers establish the earlier pattern for capability-length derivation and optional-field walking, especially around PPE thresholds and 6 GHz operation extraction.

## `sources/bpf-next/include/linux/ieee80211-ht.h`
- Purpose: 802.11n HT definitions for capabilities, operation, BAR/block-ack, MCS sets, and associated masks/enums.
- Important symbols/config: `struct ieee80211_bar`, `ieee80211_mcs_info`, `ieee80211_ht_cap`, `ieee80211_ht_operation`; HT capability and operation masks, A-MPDU sizing/density enums, SMPS values, and action-code enums.
- Dependencies: `types.h`, `if_ether.h`; many later HE/VHT headers conceptually build on HT enums/macros such as MPDU spacing and max AMPDU factors.
- Integration role: foundational ABI/header for mac80211 and cfg80211 HT IE parsing, BA negotiation, and capability advertisement.
- Risks: bitfields encode multiple spec domains in compact masks; users must apply shift/mask pairs correctly. No validation helpers are provided here, so size and endian handling are caller responsibilities.
- Study notes: this file is mostly fixed-layout spec transcription; useful anchor points are MCS encoding (`IEEE80211_HT_MCS_*`) and BA/AMPDU constants that later generations extend.

## `sources/bpf-next/include/linux/ieee80211-mesh.h`
- Purpose: 802.11 mesh networking definitions for mesh headers, configuration/path-selection elements, channel switch, RANN, and action codes.
- Important symbols/config: `struct ieee80211s_hdr`, `ieee80211_mesh_chansw_params_ie`, `ieee80211_meshconf_ie`, `ieee80211_rann_ie`; enums for PREQ flags, mesh capabilities, action codes, sync/path/metric identifiers, and root modes.
- Dependencies: only basic types and Ethernet sizes; layouts are protocol-facing packed structs.
- Integration role: used by mesh-capable wireless stack code to parse/build mesh management/action frames and reason about protocol identifiers/capability bits.
- Risks: mostly raw wire definitions with no helpers; consumers must perform their own length/endian validation. Mesh header address-extension flags (`MESH_FLAGS_AE*`) affect frame layout interpretation.
- Study notes: the file captures control-plane identifiers rather than algorithms; pairing it with HWMP/path-selection implementation is necessary to see how PREQ/PREP/RANN fields are consumed.

## `sources/bpf-next/include/linux/ieee80211-nan.h`
- Purpose: Wi-Fi Aware/NAN attribute definitions and attribute-iteration helper.
- Important symbols/config: NAN operation/device-capability bitmasks, attribute IDs, `struct ieee80211_nan_attr`, master-indication and anchor-master-info structs, and `for_each_nan_attr`.
- Dependencies: implicit use of endian helpers and `ETH_ALEN`; otherwise very lightweight.
- Integration role: higher-level NAN parsing code can walk packed NAN attributes safely-ish using the provided macro and interpret selected standard attributes.
- Risks: `for_each_nan_attr` only enforces structural bounds based on each attribute length; callers still need semantic validation for specific attribute payloads.
- Study notes: this header is intentionally small; the packed union in `ieee80211_nan_anchor_master_info` exposes both raw rank and decomposed fields, which is useful when comparing wire representation vs. local comparisons.

## `sources/bpf-next/include/linux/ieee80211-p2p.h`
- Purpose: minimal WFA P2P attribute definitions, mainly Notice of Absence encoding.
- Important symbols/config: `enum ieee80211_p2p_attr_id`, `struct ieee80211_p2p_noa_desc`, `struct ieee80211_p2p_noa_attr`, and OppPS/CTWindow masks.
- Dependencies: only `linux/types.h`; all structs are wire-format packed data.
- Integration role: lets P2P management code identify attribute IDs and parse/build NOA attributes for group-owner power-save behavior.
- Risks: no validation helpers; fixed `IEEE80211_P2P_NOA_DESC_MAX` is a local “typical max” rather than a generic parser guarantee.
- Study notes: the file is deliberately narrow. The most reusable part is the attribute ID enum, which other P2P IE parsers can switch on.

## `sources/bpf-next/include/linux/ieee80211-s1g.h`
- Purpose: 802.11ah/S1G definitions plus substantial helpers for S1G beacon layout and TIM/PVB parsing.
- Important symbols/config: S1G beacon frame-control bits and helpers (`ieee80211_is_s1g_beacon()`, `*_has_next_tbtt/cssid/ano`, `ieee80211_s1g_optional_len()`), capability/operation structs, many S1G capability masks, and the TIM parsing pipeline (`ieee80211_s1g_find_target_block()`, `*_parse_bitmap/single/olb`, `ieee80211_s1g_check_tim()`).
- Dependencies: basic wireless frame macros/types, `ETH_ALEN`, error codes like `-EINVAL`/`-ENOENT`/`-EOPNOTSUPP`, and an external `struct ieee80211_tim_ie`.
- Integration role: provides parser-side logic for a nontrivial compressed TIM encoding specific to S1G, along with capability and beacon helpers needed by 802.11ah support.
- Risks: the TIM parser is pointer-arithmetic heavy and relies on correct `tim_len` and `virtual_map` placement; bad caller validation could still mis-handle malformed frames. Encoded-block ordering is arbitrary, so worst-case parsing is linear.
- Study notes: this is one of the richer headers in the set. Follow the three encoding modes (block/single/OLB) and inversion semantics first; they are the key non-obvious S1G behavior.

## `sources/bpf-next/include/linux/ieee80211-uhr.h`
- Purpose: early 802.11bn/UHR definitions for UHR operation/capability elements, including DPS, NPCA, P-EDCA, DBE, and SMD info.
- Important symbols/config: `struct ieee80211_uhr_operation`, `ieee80211_uhr_npca_info`, `ieee80211_uhr_dps_info`, `ieee80211_uhr_dbe_info`, `ieee80211_uhr_p_edca_info`, `ieee80211_uhr_cap`, `ieee80211_uhr_cap_phy`; large MAC capability masks and validators/accessors like `ieee80211_uhr_oper_size_ok()`, `ieee80211_uhr_npca_info()`, `ieee80211_uhr_capa_size_ok()`.
- Dependencies: `types.h`, `if_ether.h`, unaligned/endian-safe comparisons via `cpu_to_le16/32`; semantics closely parallel HE/EHT variable-IE parsing patterns.
- Integration role: this is the parser/build contract for experimental or emerging UHR support; helpers encode optional-field layout decisions based on enable bits.
- Risks: many fields are draft-spec based (`P802.11bn_D1.3` comments), so layout churn is a real maintenance risk. Accessors explicitly forbid beacon-form usage for some paths; callers must respect `beacon` vs. non-beacon structure rules.
- Study notes: compare the size-walking logic with EHT; NPCA/DBE optional disabled-subchannel bitmaps are the key variable-length branches. Draft-status comments make this header especially sensitive to spec updates.

## `sources/bpf-next/include/linux/ieee80211-vht.h`
- Purpose: 802.11ac VHT definitions for capabilities, operation, MCS maps, opmode notification, and max-NSS calculation API.
- Important symbols/config: `struct ieee80211_vht_mcs_info`, `ieee80211_vht_cap`, `ieee80211_vht_operation`; VHT capability masks, channel-width enums, opmode bit enum, VHT MCS support enum, and exported `ieee80211_get_vht_max_nss()`.
- Dependencies: basic types/Ethernet sizes; consumers also need cfg80211/mac80211 logic for the exported max-NSS function implementation.
- Integration role: foundational header for VHT capability parsing and rate-control/channel-width decisions; `ieee80211_get_vht_max_nss()` is the notable cross-subsystem utility.
- Risks: VHT extended NSS bandwidth handling is subtle, which is why the max-NSS logic is centralized rather than inline. The packed structs are raw wire format and require explicit endian handling by callers.
- Study notes: focus on `supp_mcs` encoding and the `EXT_NSS_BW` related masks; later HE/EHT/UHR capabilities extend rather than replace many of these bandwidth/NSS concepts.
