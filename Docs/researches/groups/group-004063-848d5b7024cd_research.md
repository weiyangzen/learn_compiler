## `sources/bpf-next/net/ipv4/devinet.c`
Purpose: core IPv4 interface-address management for `struct in_device` / `struct in_ifaddr`. It owns device-level IPv4 config defaults, address hash tables, ioctl and rtnetlink handlers for add/delete/dump, notifier chains, lifetime expiry work, sysctl registration, and device event reactions.

Important symbols/configuration: `ipv4_devconf` and `ipv4_devconf_dflt` seed per-device/per-netns config; `ifa_ipv4_policy` validates address netlink attrs; `inet_addr_hash()`, `inet_hash_insert/remove()`, `inet_lookup_ifaddr_rcu()` back the namespace address hash; `__inet_insert_ifa()` and `__inet_del_ifa()` implement ordered primary/secondary address insertion, promotion, notifications, and route side effects; `check_lifetime()` expires or deprecates addresses; `devinet_ioctl()`, `inet_rtm_newaddr()`, `inet_rtm_deladdr()`, `inet_dump_ifaddr()`, `inet_netconf_*()` expose user/kernel control paths. `CONFIG_SYSCTL` gates a large sysctl surface and `CONFIG_IP_MULTICAST` gates multicast autojoin.

Dependencies: heavily coupled to rtnetlink/RCU, FIB helpers (`fib_add_ifaddr`, `fib_del_ifaddr`, `fib_modify_prefix_metric`), IGMP/multicast helpers, ARP/neigh params, namespace state in `net->ipv4`, and notifier consumers via `inetaddr_chain` / validator chain.

Integration role: this is the frontend that turns device registration, ioctl/netlink requests, and sysctl changes into authoritative IPv4 address state, route updates, multicast membership changes, and netlink notifications. `fib_frontend.c` depends on its address lifecycle hooks; many source-address selection helpers exported here are reused by routing/output paths.

Risks: address list mutation is subtle because of RCU + RTNL split ownership, primary/secondary promotion rules, and ordering assumptions during notifier/FIB updates. Lifetime handling batches state changes and requeues work, so timestamp/flag races matter. Sysctl writes can trigger route-cache flushes and LRO disabling; failures during device init must unwind partially initialized `in_device`s cleanly.

Study notes: trace `inetdev_init()`/`inetdev_destroy()` first, then `inet_rtm_to_ifa()` -> `__inet_insert_ifa()` and `__inet_del_ifa()` -> notifier/FIB calls. The comments around “send message first, then call notifier” explain an important netlink consistency contract.

## `sources/bpf-next/net/ipv4/esp4.c`
Purpose: software IPv4 ESP transform implementation for XFRM/IPsec. It builds outbound ESP packets, performs AEAD/authenc encryption and decryption, handles ESN header shuffling, and integrates UDP/TCP encapsulation plus ICMP error handling.

Important symbols/configuration: `struct esp_skb_cb` stores temporary crypto state in `skb->cb`; `esp_alloc_tmp()` and helpers lay out IV/request/SG scratch memory; `esp_output_head()` appends trailer/padding and manages in-place vs copied skb layout; `esp_output_tail()` submits AEAD encryption; `esp_input()` submits AEAD decryption; `esp_remove_trailer()` validates pad length and returns next header; ESN flows use `esp_output_set_extra()`, `esp_output_restore_header()`, `esp_input_set_header()`, and paired completion callbacks. `CONFIG_INET_ESPINTCP` enables TCP encapsulation paths.

Dependencies: crypto AEAD/authenc APIs, XFRM state/offload metadata, skb scatter-gather helpers, ESP trailer helpers from `net/esp.h`, TCP/UDP encapsulation helpers, PMTU/redirect handling, and input/output resume hooks in the XFRM stack.

Integration role: registered as `xfrm_type` for `IPPROTO_ESP` in `esp4_init()`. Outbound packets enter via `esp_output()`, inbound via `esp_input()`, and upper XFRM layers resume processing through `xfrm_output_resume()` / `xfrm_input_resume()`. It is the software fallback and baseline behavior that offload code mirrors.

Risks: scratch-buffer ownership and SG page refs are easy to leak or double-release; ESN modifies header layout transiently and must be restored on all completion paths; transport encapsulation changes checksum/protocol expectations; `esp_remove_trailer()` trusts decrypted padding structure and treats dummy packets specially (`IPPROTO_NONE`). MTU checks differ between plain ESP, UDP, and TCP encap.

Study notes: follow outbound in order `esp_output()` -> `esp_output_head()` -> `esp_output_tail()` -> completion callback, then inbound `esp_input()` -> completion -> `esp_input_done2()`. The ESN logic is easier to understand if you track the temporary 4-byte header shift explicitly.

## `sources/bpf-next/net/ipv4/esp4_offload.c`
Purpose: IPv4 ESP GRO/GSO and XFRM offload glue. It lets NIC/XFRM offload paths reuse ESP semantics while segmenting, receiving, or transmitting offloaded encrypted traffic.

Important symbols/configuration: `esp4_gro_receive()` recognizes inbound ESP, reconstructs secpath/XFRM state, and hands to `xfrm_input()`; `esp4_gso_segment()` strips ESP outer crypto framing before delegating segmentation by outer mode; `esp_xmit()` prepares outbound offload metadata, handles fallback to software crypto when hardware features do not match, and supports special UDP-encap correction. `esp_type_offload` wires `input_tail`, `xmit`, and `encap`; `esp4_offload` wires GRO/GSO callbacks.

Dependencies: `xfrm_offload(skb)` metadata, `sec_path`, hardware feature bits such as `NETIF_F_HW_ESP` / `NETIF_F_HW_ESP_TX_CSUM`, outer-mode segmentation helpers, `esp_output_head()` / `esp_output_tail()` from `esp4.c`, and generic inet offload registration.

Integration role: extends the ESP transform into NIC-assisted and GRO/GSO pipelines. It bridges between XFRM state and device capabilities, deciding whether to mark for device transmit or fall back to software encryption, and ensures segmentation happens on the decrypted logical payload shape.

Risks: offload behavior depends on subtle feature negotiation between `skb->dev`, `x->xso.dev`, `gso_partial_features`, and encapsulation type. Header pointer semantics differ from the main XFRM path, especially for UDP encapsulation, and the code explicitly patches `iph->protocol` in one offload case. Sequence number accounting for GSO segments is easy to get wrong.

Study notes: compare `esp_xmit()` with `esp_output()` in `esp4.c`; the differences reveal exactly what the offload path assumes the NIC will do. GRO receive also shows how inbound offloaded packets are reattached to normal XFRM processing.

## `sources/bpf-next/net/ipv4/fib_frontend.c`
Purpose: IPv4 FIB control-plane frontend. It manages FIB table creation/lookup, route ioctl/rtnetlink parsing, source validation/RPF checks, address-type queries, per-net FIB lifecycle, and reaction to device/address notifier events.

Important symbols/configuration: `fib_new_table()` / `fib_get_table()` allocate and find tables; `fib_unmerge()` splits merged local/main tables when policy rules require it; `__inet_dev_addr_type()` backs `inet_addr_type*()` helpers; `fib_validate_source()` / `__fib_validate_source()` implement martian/RPF logic; `rtentry_to_fib_config()` and `rtm_to_fib_config()` convert legacy ioctl and rtnetlink requests into `struct fib_config`; `inet_rtm_newroute()`, `inet_rtm_delroute()`, `inet_dump_fib()` expose routing netlink operations; `fib_magic()`, `fib_add_ifaddr()`, `fib_del_ifaddr()`, `fib_modify_prefix_metric()` synthesize kernel-managed local/broadcast/prefix routes from interface address state.

Dependencies: `devinet.c` address events and lookups, FIB tables/trie/semantics modules, l3mdev/VRF helpers, nexthop/LWT validation, route cache flushing, notifier infrastructure, and netlink FIB lookup socket support (`NETLINK_FIB_LOOKUP`).

Integration role: it is the orchestration layer between interface state, user-space route configuration, per-netns FIB tables, and runtime routing validation. It registers route rtnetlink handlers and listens to device and inetaddr notifiers to keep kernel-generated routes aligned with address/device transitions.

Risks: local/main table merge/unmerge behavior affects rule semantics and route visibility. The source-validation path is performance-sensitive and correctness-critical; it conditionally shortcuts full FIB lookup based on rule/local-route state. Automatic route generation/deletion from interface addresses has complex edge cases around secondaries, broadcast addresses, and VRFs.

Study notes: read `fib_add_ifaddr()` and `fib_del_ifaddr()` together with `devinet.c` insertion/deletion paths. For packet-path behavior, `fib_validate_source()` and `fib_compute_spec_dst()` are the main runtime consumers of FIB state.

## `sources/bpf-next/net/ipv4/fib_lookup.h`
Purpose: small internal header for IPv4 FIB lookup/semantics code. It defines alias metadata and declares the core semantic helpers shared across FIB source files.

Important symbols/configuration: `struct fib_alias` represents a trie leaf alias with route info pointer, DSCP/type/state/default-order metadata, and offload/trap flags. `FA_S_ACCESSED` plus `fib_alias_accessed()` lazily marks alias use. Prototypes expose `fib_create_info()`, `fib_nh_match()`, `fib_metrics_match()`, `fib_dump_info()`, `rtmsg_fib()`, and `fib_nlmsg_size()`. `fib_result_assign()` sets `res->fi` and primary `nhc` without refcounting, relying on RCU. `fib_props` describes route-type error/scope semantics.

Dependencies: `ip_fib.h`, nexthop APIs, DSCP types, and the implementation files in this directory.

Integration role: establishes the shared contract between trie lookup code and semantic/rtnetlink code. The `fib_alias` fields explain what lookup results can carry beyond a plain `fib_info`.

Risks: `fib_result_assign()` is intentionally refcount-free, so callers must obey RCU/lifetime rules. Alias state and offload flags are shared mutable fields and are updated with minimal synchronization.

Study notes: keep this header handy when reading `fib_semantics.c`; it defines the data model that many otherwise opaque helper signatures manipulate.

## `sources/bpf-next/net/ipv4/fib_notifier.c`
Purpose: IPv4 wrapper around generic FIB notifier infrastructure. It sets AF-specific family/sequence behavior and provides per-net registration glue.

Important symbols/configuration: `call_fib4_notifier()` and `call_fib4_notifiers()` stamp `AF_INET`; `call_fib4_notifiers()` also increments `net->ipv4.fib_seq`; `fib4_seq_read()` combines IPv4 route sequence with rules sequence; `fib4_dump()` emits both rules and route state; `fib4_notifier_ops_template` defines notifier ops; `fib4_notifier_init()` / `fib4_notifier_exit()` manage per-net registration.

Dependencies: generic `fib_notifier` framework, fib rules dumping, route notification dump path (`fib_notify()`), net namespace IPv4 state.

Integration role: provides change sequencing and dump callbacks so listeners can subscribe to consistent IPv4 FIB/rule change streams. Other files call `call_fib4_notifiers()` for nexthop and route events.

Risks: correctness depends on monotonically updating `fib_seq` in sync with visible state changes; consumers likely rely on this for resync decisions. This file is thin, so most subtlety lives in the generic notifier layer and callers.

Study notes: treat it as the AF_INET adapter layer. The important detail is that rules sequence and route sequence are combined for a single IPv4 consistency token.

## `sources/bpf-next/net/ipv4/fib_rules.c`
Purpose: IPv4 policy-routing rules implementation. It defines the IPv4-specific rule match fields, default rules, rule netlink encoding/decoding, lookup callbacks, and cache-flush behavior.

Important symbols/configuration: `struct fib4_rule` extends generic `fib_rule` with src/dst prefix fields, DSCP/TOS matching state, and optional `tclassid`; `fib4_rule_action()`, `fib4_rule_match()`, and `fib4_rule_suppress()` are the key lookup callbacks; `fib4_rule_configure()` parses rule attrs, validates DSCP/TOS semantics, unmerges local/main tables, allocates implicit tables, and updates netns flags; `fib4_rule_delete()` mirrors accounting cleanup; `fib4_rule_fill()` and `fib4_rule_nlmsg_payload()` serialize rules. `CONFIG_IP_ROUTE_CLASSID` adds classid accounting.

Dependencies: generic `fib_rules` core, DSCP helpers, FIB table lookup, l3mdev, per-net flags in `net->ipv4`, and `fib_unmerge()` from `fib_frontend.c`.

Integration role: this is the policy layer that `__fib_lookup()` uses before any table lookup. It decides which table to query, whether results are suppressed, and whether flow dissection is required for port/proto matching.

Risks: DSCP vs legacy TOS handling is nuanced; the code explicitly forbids ambiguous combinations and preserves old masked-TOS behavior. Rule install/delete mutates `fib_has_custom_rules` and `fib_rules_require_fldissect`, which affects fast paths elsewhere. Unmerging tables on rule changes is a structural side effect, not just metadata.

Study notes: start with `fib4_rules_ops_template`, then read `fib4_rule_configure()` and `fib4_rule_match()`. `__fib_lookup()` is the bridge from packet/flow lookup into the rules engine.

## `sources/bpf-next/net/ipv4/fib_semantics.c`
Purpose: core IPv4 route semantics and nexthop management. It owns `fib_info` creation/deduplication/lifetime, nexthop validation, route netlink serialization, dead/linkdown synchronization, path selection, prefsrc derivation, and multipath balancing.

Important symbols/configuration: `fib_props[]` maps route types to scope/error semantics; `fib_nh_common_release()`, `fib_nh_init()`, `fib_check_nh*()` validate and own nexthop/device/gateway state; `fib_info_hash_*()` and `fib_find_info*()` deduplicate `fib_info`; `fib_create_info()` is the central route-object constructor; `fib_metrics_match()` and `fib_nh_match()` compare existing routes; `fib_dump_info()` and `rtmsg_fib()` emit rtnetlink messages; `fib_sync_down_addr()`, `fib_sync_down_dev()`, `fib_sync_up()`, `fib_sync_mtu()` propagate address/device changes into nexthop/route state; `fib_select_default()`, `fib_select_multipath()`, and `fib_select_path()` choose output paths; `fib_result_prefsrc()` derives source addresses using `dev_addr_genid`.

Dependencies: device/address helpers from `devinet.c`, FIB frontend/table code, neighbour/ARP/ND state, lwtunnel/nexthop objects, IPv6 gateway validation for cross-family via routes, route metrics, and notifier code.

Integration role: this is the semantic heart below rtnetlink parsing and above trie storage. `fib_frontend.c` produces `fib_config`; this file turns it into validated reusable `fib_info` objects and maintains their operational state as devices, neighbours, and addresses change.

Risks: object lifetime is RCU-heavy and split across `fib_treeref`, `fib_clntref`, device trackers, percpu route caches, and nexthop exception tables. Nexthop validation mixes scope rules, recursive gateway resolution, ONLINK overrides, and cross-family gateway support. Multipath rebalance and dead/linkdown propagation alter route usability dynamically and can affect selection without changing table contents.

Study notes: the highest-value reading order is `fib_create_info()` -> `fib_nh_init()/fib_check_nh*()` -> `fib_find_info()` -> `fib_select_path()`. The long gateway-scope comment is the design key for understanding why the nexthop validation code is so complex.
