## `sources/bpf-next/include/net/bluetooth/mgmt.h`
Purpose: wire-format contract for the BlueZ management protocol between kernel Bluetooth core and management clients. It defines controller-independent opcodes, status codes, events, fixed/variable payload structs, and bitfields for settings/capabilities.

Important symbols/configuration: `MGMT_INDEX_NONE`, `MGMT_STATUS_*`, `struct mgmt_hdr`, `struct mgmt_tlv`, `struct mgmt_addr_info`, then a large opcode/event namespace `MGMT_OP_*` / `MGMT_EV_*`. Many payloads are `__packed` with explicit little-endian fields (`__le16`, `__le32`, `__le64`) and trailing flex arrays. Settings/capabilities are encoded as bitmasks such as `MGMT_SETTING_*`, `MGMT_ADV_FLAG_*`, `MGMT_PHY_*`.

Dependencies: relies on kernel Bluetooth base types/macros not shown here, especially `bdaddr_t`, `HCI_MAX_NAME_LENGTH`, `HCI_MAX_SHORT_NAME_LENGTH`, `HCI_MAX_AD_LENGTH`, `BIT()`, `__struct_group`, `offsetof`, and endian typedefs.

Integration role: ABI-critical header for mgmt command submission and async event decoding. It sits at the boundary between controller-management logic and any code that constructs/parses mgmt packets, including discovery, pairing, privacy, advertising, PHY config, mesh, and monitoring.

Risks: heavy use of packed structs plus flexible arrays means length validation is mandatory in consumers; wrong `*_SIZE` usage or endian handling will corrupt protocol parsing. Some commands/events have versioned or extended variants (`*_EXT_*`, OOB ext data, adv monitor RSSI, ext adv params/data), so feature negotiation matters. `struct mgmt_tlv` is guarded by a `static_assert`, indicating layout fragility.

Study notes: read this as a protocol catalog, not algorithmic code. Group it mentally into controller info/settings, key material loading, pairing/auth, discovery, advertising, mesh, and event notifications. The size macros define minimum fixed prefixes before variable-length tails.

## `sources/bpf-next/include/net/bluetooth/rfcomm.h`
Purpose: public/internal definitions for Bluetooth RFCOMM, covering frame encodings, DLC/session state, socket-facing structs, tty/ioctl ABI, and core function prototypes.

Important symbols/configuration: protocol constants (`RFCOMM_SABM`, `RFCOMM_UIH`, MCC command types, V.24 modem bits, RPN settings), frame structs (`rfcomm_hdr`, `rfcomm_cmd`, `rfcomm_pn`, `rfcomm_rpn`, `rfcomm_msc`), core runtime structs (`rfcomm_session`, `rfcomm_dlc`, `rfcomm_pinfo`), refcount helpers, throttle helpers, socket options (`RFCOMM_CONNINFO`, `RFCOMM_LM_*`), and tty ioctls (`RFCOMMCREATEDEV`, etc.). `CONFIG_BT_RFCOMM_TTY` gates tty support.

Dependencies: kernel socket/bluetooth infrastructure types such as `bdaddr_t`, `struct bt_sock`, `struct socket`, `struct sk_buff`, `struct list_head`, `struct timer_list`, `mutex`, `refcount_t`, and ioctl macros.

Integration role: central contract between RFCOMM core, RFCOMM socket layer, and optional RFCOMM TTY emulation. `rfcomm_dlc` is the key per-channel state object; `rfcomm_session` owns shared transport state and DLC lists.

Risks: concurrency/lifetime management is important here. `rfcomm_dlc` mixes timers, queues, mutex, callbacks, and manual refcounting; misuse of `rfcomm_dlc_hold/put()` or throttle bits can produce leaks or use-after-free. Many bitfields/flags encode state machine progress rather than type-safe enums.

Study notes: start from `rfcomm_dlc` and its callbacks, then map outward to session ownership and socket/TTY exposure. The on-wire structs are small and packed; the larger interest is the session/DLC state model and user ABI surfaces.

## `sources/bpf-next/include/net/bluetooth/sco.h`
Purpose: minimal socket ABI header for SCO Bluetooth connections.

Important symbols/configuration: `SCO_DEFAULT_MTU`, `struct sockaddr_sco`, socket option `SCO_OPTIONS` with `struct sco_options`, and `SCO_CONNINFO` with `struct sco_conninfo`.

Dependencies: standard socket-family and Bluetooth address types (`sa_family_t`, `bdaddr_t`), plus fixed-width userspace-visible integer types.

Integration role: defines the userspace/kernel interface for SCO socket addressing and querying MTU / connection metadata.

Risks: this is small but ABI-visible; field layout must remain stable. No internal validation logic appears here, so callers must interpret `mtu`/`hci_handle` consistently with implementation elsewhere.

Study notes: mostly a syscall/ioctl-facing contract. Compared with RFCOMM, SCO here exposes very little policy or runtime state.

## `sources/bpf-next/include/net/bond_3ad.h`
Purpose: data model and API for bonding mode 802.3ad/LACP, including protocol PDUs, state-machine enums, per-port/per-aggregator state, statistics, and exported control hooks.

Important symbols/configuration: EtherType/timer constants (`PKT_TYPE_LACPDU`, `AD_TIMER_INTERVAL`, `AD_LACP_{SLOW,FAST}`), state enums for RX/periodic/mux/TX/churn machines, packed wire PDUs (`lacpdu_t`, `bond_marker_t` and headers), runtime structs (`aggregator_t`, `port_t`, `ad_bond_info`, `ad_slave_info`), and exported functions such as `bond_3ad_initialize()`, `bond_3ad_lacpdu_recv()`, `bond_3ad_state_machine_handler()`.

Dependencies: generic netdevice/skbuff/ethernet headers, bonding core forward declarations (`struct bonding`, `struct slave`, `struct ad_info`), RCU annotations, atomics, workqueues, and byte-order types.

Integration role: mode-specific engine behind bonding’s 802.3ad support. It plugs into the generic bonding layer via the exported init/bind/link-change/state-machine/statistics entry points and holds the protocol state that generic bonding does not understand.

Risks: packed protocol structs and many standard-derived state machines mean correctness depends on strict field layout and synchronized state transitions. `port_t` stores many timers/counters/state flags without type isolation, so races with work handlers are a likely failure surface. `#pragma pack` and `__ia64__` conditionals indicate architecture-sensitive layout concerns.

Study notes: separate protocol serialization (`lacpdu`, `marker`) from runtime coordination (`port`, `aggregator`). The enums map directly to 802.3ad clause state machines, so standard text likely mirrors these names closely.

## `sources/bpf-next/include/net/bond_alb.h`
Purpose: definitions for bonding adaptive load balancing modes, especially transmit load balancing (TLB) and receive load balancing (RLB).

Important symbols/configuration: rebalance/learning timing constants (`ALB_TIMER_TICKS_PER_SEC`, `BOND_TLB_REBALANCE_INTERVAL`, `RLB_UPDATE_DELAY`, `RLB_PROMISC_TIMEOUT`), hash-table sizes (`TLB_HASH_TABLE_SIZE`, `RLB_HASH_TABLE_SIZE`), per-client structs (`tlb_client_info`, `rlb_client_info`), per-slave bookkeeping (`tlb_slave_info`), and global ALB state (`alb_bond_info`). Exported hooks include `bond_alb_initialize()`, `bond_alb_xmit()`, `bond_alb_monitor()`, and MAC/VLAN helpers.

Dependencies: bonding/slave forward declarations, Ethernet constants, `struct sk_buff`, `struct net_device`, and workqueue APIs through function prototypes.

Integration role: mode-specific balancing layer used by the generic bonding driver for TLB/ALB transmit path selection, RX client tracking, failover handling, and periodic rebalance/ARP-learning behavior.

Risks: client tables are manual hash structures with linked-list indices and replacement-on-collision semantics for RLB. That design is compact but can create stale mappings or update races if locking is wrong. Timing constants are semantically important; comments note some must never be zero.

Study notes: focus on the data structures first. `tx_hashtbl` and `rx_hashtbl` represent the core decision memory for outbound and inbound balancing, and `alb_bond_info` carries the mode’s periodic-control flags/counters.

## `sources/bpf-next/include/net/bond_options.h`
Purpose: option metadata and parsing/setter API for bonding configuration.

Important symbols/configuration: option/value flags (`BOND_OPTFLAG_*`, `BOND_VALFLAG_*`), option ID enum `BOND_OPT_*`, `struct bond_opt_value` for typed/raw option transport, `struct bond_option` for registry entries, and helper initializers `bond_opt_initval`, `bond_opt_initstr`, `bond_opt_initextra`, `bond_opt_slave_initval`.

Dependencies: generic kernel types/macros (`BIT`, `ULLONG_MAX`, `memset`, `memcpy`), netlink ack/attribute forward declarations, and `struct net_device` via the union member.

Integration role: likely shared by netlink/sysfs/module-param parsing paths to normalize option lookup, validation, value mapping, and invoking per-option setter callbacks on `struct bonding`.

Risks: `bond_opt_value` has dual string/value semantics plus an `extra` buffer capped at 16 bytes; callers must respect the “either string or numeric value” contract. The raw-value path (`BOND_OPTFLAG_RAWVAL`) shifts parsing responsibility into option-specific handlers, increasing surface for inconsistency.

Study notes: treat this as the schema layer for bond parameters. `unsuppmodes` and `values` are the key bridges from generic configuration text/numeric input into mode-specific validity checks.

## `sources/bpf-next/include/net/bonding.h`
Purpose: main internal header for the bonding driver, defining core runtime objects (`bonding`, `slave`, parameters), helper macros, inline policy helpers, and subsystem integration entry points.

Important symbols/configuration: `struct bond_params`, `struct slave`, `struct bonding`, slave-list iteration helpers, activity/link-state helpers, ARP/IPv6 target helpers, mode predicates (`bond_is_lb`, `bond_mode_uses_xmit_hash`, etc.), and a large set of exported functions for creation, enslaving/releasing, transmit hashing, sysfs/debugfs/netlink/procfs integration, work scheduling, and active-slave management.

Dependencies: extensive kernel networking infrastructure: netdevice, timers, procfs, netpoll, inet/ipv6 helpers, workqueues, XFRM offload, BPF/XDP, RCU, and the mode-specific headers `bond_3ad.h`, `bond_alb.h`, `bond_options.h`.

Integration role: this is the bonding subsystem’s central structural contract. Mode-specific code, control-plane code, and data-plane code all depend on these types and inline helpers to maintain common semantics for link state, notification, and slave selection.

Risks: this header exposes many mutable fields and inline state transitions, so invariants are distributed rather than encapsulated. RCU, RTNL, workqueue, and spinlock rules are mixed in comments and helper usage; callers must honor the documented locking context. Boolean state is often packed into bitfields/flags, which can obscure ordering and notification semantics.

Study notes: begin with `struct bonding` and `struct slave`, then read the inline helpers as the canonical policy for state transitions. The mode predicates explain which parameters matter in which modes and are a good map for later implementation study.

## `sources/bpf-next/include/net/bpf_sk_storage.h`
Purpose: interface for BPF local storage attached to sockets, including lifecycle hooks, helper prototypes exposed to BPF programs, and optional diagnostic export support.

Important symbols/configuration: `bpf_sk_storage_free()`, helper proto exports (`bpf_sk_storage_get_proto`, `*_delete_*`, tracing variants), clone support `bpf_sk_storage_clone()`, and diag helpers `bpf_sk_storage_diag_alloc/free/put()`. All diagnostic/clone functions are gated by `CONFIG_BPF_SYSCALL`, with inline no-op stubs otherwise.

Dependencies: BPF core types (`struct bpf_func_proto`, `linux/bpf_local_storage.h`), socket core (`struct sock`), sock_diag/BTF UAPI headers, netlink attrs, and skb for diagnostic serialization.

Integration role: bridge between socket lifecycle and generic BPF local-storage infrastructure. It also exposes the helper signatures that verifier/runtime code uses for BPF program access.

Risks: storage cloning and free paths are lifetime-sensitive because sockets can be cloned, diagnosed, and destroyed under RCU-heavy networking code. The config-gated stubs return success/NULL, so callers must be prepared for feature absence without assuming behavior happened.

Study notes: this file is mostly API surface. The most informative split is runtime helper exposure vs. syscall/diagnostic support.

## `sources/bpf-next/include/net/busy_poll.h`
Purpose: inline helpers and declarations for low-latency busy polling around NAPI/socket receive paths.

Important symbols/configuration: `MIN_NAPI_ID`, `napi_id_valid()`, `BUSY_POLL_BUDGET`, sysctl externs `sysctl_net_busy_read` / `sysctl_net_busy_poll`, socket eligibility helper `sk_can_busy_loop()`, NAPI loop declarations, time helpers `busy_loop_current_time()`, timeout helpers, and propagation helpers `skb_mark_napi_id()`, `sk_mark_napi_id()`, `sk_mark_napi_id_set()`, `sk_mark_napi_id_once()`.

Dependencies: netdevice/NAPI/GRO types, scheduler timing/signal helpers, socket fields like `sk_ll_usec`, `sk_napi_id`, `sk_prefer_busy_poll`, `sk_busy_poll_budget`, and queue-mapping helpers `sk_rx_queue_update/set()`.

Integration role: shared utility layer used by transport/protocol code and drivers to connect packets, sockets, and NAPI instances so userspace polling can actively drive packet processing on the “right” NAPI context.

Risks: behavior is highly config- and timing-dependent. The time arithmetic uses shifted nanoseconds and `time_after()`, so units must stay consistent. NAPI ID propagation is performance-critical and concurrency-sensitive; overwriting a valid `skb->napi_id` is explicitly avoided.

Study notes: read the file as two halves: config-enabled public declarations, then small inline propagation/timeout helpers. The core abstraction is “remember which NAPI instance serviced this flow, then busy-poll it later.”

## `sources/bpf-next/include/net/calipso.h`
Purpose: definitions for CALIPSO IPv6 security labeling support per RFC 5570.

Important symbols/configuration: DOI constants (`CALIPSO_DOI_UNKNOWN`, `CALIPSO_MAP_*`), `struct calipso_doi` with `refcount`, `list`, and `rcu` fields, sysctl externs `calipso_cache_enabled` / `calipso_cache_bucketsize`, and public API `calipso_init()`, `calipso_exit()`, `calipso_validate()` gated by `CONFIG_NETLABEL`.

Dependencies: NetLabel/request-socket/skbuff infrastructure, RCU, list management, refcounting, and unaligned-access helpers.

Integration role: NetLabel/CALIPSO support layer for managing DOI definitions and validating CALIPSO IPv6 options on packets. The config stubs make the interface compile away cleanly when NetLabel is disabled.

Risks: DOI objects are refcounted and RCU-managed, so readers/writers must coordinate correctly. Validation is security-relevant; a permissive stub returning `true` when `CONFIG_NETLABEL` is disabled is intentional but means policy is entirely absent in that build.

Study notes: this header is small but security-sensitive. The most important clue is the lifetime model in `struct calipso_doi`; implementation study should focus on DOI lookup/cache/update and packet-option parsing.

## `sources/bpf-next/include/net/can.h`
Purpose: defines CAN-specific skb extension payload carried alongside generic socket buffers.

Important symbols/configuration: `struct can_skb_ext` with `can_iif`, `can_framelen`, `can_gw_hops`, and `can_ext_flags`. The comment documents each field’s meaning, especially echo frame length caching and gateway TTL-like hop tracking.

Dependencies: none visible beyond primitive integer types and whatever skb extension mechanism includes this header elsewhere.

Integration role: compact metadata carrier for CAN stack paths that need per-skb auxiliary state not stored in the base skb.

Risks: very ABI/structure-layout sensitive if embedded in generic skb extension handling. Field semantics are compact and easy to misuse, especially `can_framelen` as cached length and `can_gw_hops` as mutable forwarding counter.

Study notes: this is a pure data definition. The 2026 copyright suggests recent or refreshed code, so nearby users likely reveal newer CAN skb-extension patterns.

## `sources/bpf-next/include/net/cfg80211-wext.h`
Purpose: transitional API exposing Wireless Extensions handlers implemented on top of cfg80211 for drivers not fully converted away from WEXT.

Important symbols/configuration: prototypes for standard WEXT operations such as `cfg80211_wext_giwname`, `siwmode/giwmode`, `siwscan/giwscan`, range/RTS/frag/retry getters/setters.

Dependencies: `struct net_device`, Wireless Extensions request types (`struct iw_request_info`, `union iwreq_data`), and `net/iw_handler.h`.

Integration role: adapter layer between legacy WEXT ioctl-style driver interfaces and cfg80211-backed implementations. Drivers can plug these handlers into their wireless extension tables instead of implementing each one independently.

Risks: WEXT is legacy and semantically narrower than cfg80211/nl80211, so translation gaps or partially supported operations are likely. This header exposes only prototypes, meaning behavior differences depend entirely on implementation elsewhere.

Study notes: treat this as a compatibility shim surface. The repeated function naming mirrors WEXT command families, which helps map old driver hooks to cfg80211-backed helpers.
