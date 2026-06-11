## `sources/bpf-next/net/vmw_vsock/vmci_transport_notify.c`
- Purpose: packet-based VMCI vsock notification backend implementing poll/recv/send callbacks in `vmci_transport_notify_pkt_ops`; manages peer wakeups for readable/writable queue conditions.
- Important symbols/config: `PKT_FIELD()` aliases `vmci_trans(vsk)->notify.pkt.*`; behavior is heavily gated by `VSOCK_OPTIMIZATION_WAITING_NOTIFY` and `VSOCK_OPTIMIZATION_FLOW_CONTROL`. Core paths are `send_waiting_read()`, `send_waiting_write()`, `vmci_transport_send_read_notification()`, and packet handlers for `WROTE/READ/WAITING_*`.
- Dependencies: relies on VMCI queue helpers (`vmci_qpair_*`), transport send helpers (`vmci_transport_send_{read,wrote,...}`), socket callbacks (`sk->sk_write_space`, `vsock_data_ready`), and per-socket transport state in `vmci_trans(vsk)`.
- Integration role: plugs into stream poll/block/dequeue/enqueue flow; it records queue generation/wrap state, sends explicit waiting packets before blocking, and clears waiting flags when peer notifications are successfully transmitted.
- Risks: resend logic only logs after `VMCI_TRANSPORT_MAX_DGRAM_RESENDS`; comments note missing deferred retry work. Queue-generation math and wrap detection are correctness-critical. Build-time feature flags create materially different runtime behavior paths.
- Study notes: compare with `vmci_transport_notify_qstate.c` to see old/new protocol split; watch `write_notify_window` shrink/grow rules, since that is the flow-control mechanism.

## `sources/bpf-next/net/vmw_vsock/vmci_transport_notify.h`
- Purpose: shared notification interface/header for VMCI vsock notify implementations.
- Important symbols/config: defines `VSOCK_OPTIMIZATION_WAITING_NOTIFY`, optional `VSOCK_OPTIMIZATION_FLOW_CONTROL`, `VMCI_TRANSPORT_MAX_DGRAM_RESENDS`, per-call scratch structs `vmci_transport_recv_notify_data` and `vmci_transport_send_notify_data`, and the callback vtable `struct vmci_transport_notify_ops`.
- Dependencies: includes VMCI kernel headers plus `vmci_transport.h`; consumers depend on `struct sock`, `struct vsock_sock`, `struct vmci_transport_packet`, and `sockaddr_vm`.
- Integration role: abstracts notification strategy selection; exports both `vmci_transport_notify_pkt_ops` and `vmci_transport_notify_pkt_q_state_ops`.
- Risks: compile-time protocol knobs change ABI/behavior expectations between endpoints; the exported ops table contract is broad, so partial implementations must still satisfy socket lifecycle expectations.
- Study notes: this header is the best map for how recv/send/poll hooks are sequenced in the transport.

## `sources/bpf-next/net/vmw_vsock/vmci_transport_notify_qstate.c`
- Purpose: alternate VMCI notify backend using queue-state inference rather than explicit waiting packets for most conditions.
- Important symbols/config: `PKT_FIELD()` maps into `notify.pkt_q_state`; exported ops table is `vmci_transport_notify_pkt_q_state_ops`. Helpers include `vsock_block_update_write_window()`, `vmci_transport_notify_waiting_write()`, and read/write handlers for only `READ` and `WROTE` packet types.
- Dependencies: same VMCI queue/send APIs as packet mode, but fewer packet types; uses `smp_mb()` around queue fullness/emptiness checks.
- Integration role: supports “always on control packet” operation with simpler receive/send hooks; `recv_pre_dequeue`/`send_pre_block`/`send_pre_enqueue` are explicit NOPs here.
- Risks: heuristics infer peer waiting state from transitions like queue becoming full/empty; that is simpler but more timing-sensitive. Memory barriers are essential for correct visibility of queue state.
- Study notes: useful contrast with `vmci_transport_notify.c`: qstate mode removes explicit `WAITING_READ/WAITING_WRITE` packet handling and instead derives notifications from queue occupancy edges.

## `sources/bpf-next/net/vmw_vsock/vsock_addr.c`
- Purpose: small helper library for `sockaddr_vm` initialization, validation, comparison, and casting.
- Important symbols: `vsock_addr_init()`, `vsock_addr_validate()`, `vsock_addr_bound()`, `vsock_addr_unbind()`, `vsock_addr_equals_addr()`, `vsock_addr_cast()`. Validation only permits `VMADDR_FLAG_TO_HOST`.
- Dependencies: kernel socket types plus `net/vsock_addr.h`; all helpers are exported with `EXPORT_SYMBOL_GPL`.
- Integration role: centralizes basic vsock address handling for transports and socket code.
- Risks: `vsock_addr_cast()` only length-checks and then trusts structure layout; callers must provide a correctly sized object. Validation is intentionally minimal and does not check CID/port ranges beyond family/flags.
- Study notes: this file is pure utility code and likely stable ABI surface for in-kernel callers.

## `sources/bpf-next/net/vmw_vsock/vsock_bpf.c`
- Purpose: adds BPF sockmap/sk_msg support to vsock by swapping the socket proto operations.
- Important symbols: `vsock_bpf_recvmsg()`, `vsock_bpf_update_proto()`, `vsock_bpf_build_proto()`, `vsock_bpf_rebuild_protos()`. `vsock_prot_saved` plus `vsock_prot_lock` cache/rebuild the wrapped `struct proto`.
- Dependencies: `sk_psock`, sockmap helpers (`sock_map_close`, `sk_msg_recvmsg`, `sk_msg_is_readable`), core vsock recvmsg helpers, and transport capability `vsk->transport->read_skb`.
- Integration role: when a psock is attached, recvmsg first prefers BPF ingress queues; if queues are empty but regular vsock data exists, it falls back to native vsock receive logic.
- Risks: correctness depends on clean proto replacement/restoration and matching `saved_write_space`; races are handled with acquire/release pairs, but stale proto assumptions would be dangerous. Unsupported transports fail with `-EOPNOTSUPP`.
- Study notes: the key design is proto interposition, not a separate receive path; compare with `net/unix/unix_bpf.c` as noted in the file header.

## `sources/bpf-next/net/vmw_vsock/vsock_loopback.c`
- Purpose: loopback vsock transport that routes packets locally using `virtio_transport_common` APIs.
- Important symbols: global `the_vsock_loopback`, transport descriptor `loopback_transport`, worker `vsock_loopback_work()`, and module init/exit functions.
- Dependencies: virtio-vsock transport helpers (`virtio_transport_*`, `virtio_vsock_skb_queue_*`), workqueues, skb queues, and `vsock_core_register()/unregister()`.
- Integration role: advertises local CID `VMADDR_CID_LOCAL`, queues outbound skbs, then asynchronously feeds them back through `virtio_transport_recv_pkt()` after TAP delivery and sent-byte accounting.
- Risks: packet processing is serialized through one workqueue/queue pair; backlog or shutdown ordering bugs would affect local-only communication. `seqpacket` is gated by `vsock_net_mode_global(vsk)`.
- Study notes: this is a thin transport adapter; most semantics come from the shared virtio transport implementation referenced through the function table.

## `sources/bpf-next/net/wireless/Kconfig`
- Purpose: cfg80211/wireless configuration surface for build-time feature selection.
- Important symbols/config: top-level `CFG80211`, legacy WEXT knobs (`WEXT_CORE/PROC/PRIV`, `CFG80211_WEXT`), certification/regdb options (`CFG80211_CERTIFICATION_ONUS`, `CFG80211_REQUIRE_SIGNED_REGDB`, `CFG80211_USE_KERNEL_REGDB_KEYS`, `CFG80211_EXTRA_REGDB_KEYDIR`), regulatory relaxations, debugfs, CRDA, default powersave, and `CFG80211_KUNIT_TEST`.
- Dependencies: many options key off `EXPERT`, `DEBUG_FS`, `PROC_FS`, `KUNIT`, and `CFG80211_CERTIFICATION_ONUS`; `CFG80211` selects `FW_LOADER`, `CRC32`, and conditionally `CRYPTO_SHA256`.
- Integration role: controls which source files and code paths from `net/wireless` compile, including test objects and generated cert support.
- Risks: certification/regulatory options materially affect compliance behavior; enabling relaxation features without matching userspace/driver support is explicitly warned against.
- Study notes: this file is essential context for understanding why some code is wrapped in `#ifdef CONFIG_CFG80211_*`.

## `sources/bpf-next/net/wireless/Makefile`
- Purpose: build graph for cfg80211 and wireless extension objects.
- Important symbols/config: `obj-$(CONFIG_CFG80211) += cfg80211.o`, `cfg80211-y` object list, optional `debugfs.o`, WEXT compatibility objects, and generated sources `shipped-certs.c` / `extra-certs.c`.
- Dependencies: generated cert sources consume `net/wireless/certs/*.hex` or external `.x509` files via `CONFIG_CFG80211_EXTRA_REGDB_KEYDIR`; `CFLAGS_trace.o := -I$(src)` gives trace compilation access to local headers.
- Integration role: assembles the monolithic `cfg80211.o` from many translation units and wires optional regdb certificate embedding into the final object.
- Risks: generation rules are shell-heavy; malformed external key dirs or empty command substitution are guarded but still build-fragile. Generated cert blobs directly affect regulatory signature trust roots.
- Study notes: `clean-files` confirms these generated `.c` files are build artifacts, not source-controlled logic.

## `sources/bpf-next/net/wireless/ap.c`
- Purpose: AP/GO shutdown helper implementation.
- Important symbols: internal `___cfg80211_stop_ap()` does per-link checks and cleanup; public `cfg80211_stop_ap()` either targets one link or iterates `for_each_valid_link`.
- Dependencies: driver op `rdev->ops->stop_ap`, nl80211 notification `nl80211_send_ap_stopped()`, QoS map reset, DFS update scheduling, and disconnect work scheduling.
- Integration role: normalizes AP teardown state in `wireless_dev`, clears beacon/chandef/SSID state, and notifies userspace after successful driver stop.
- Risks: multi-link behavior preserves the last nonzero error when stopping all links, so partial failure is possible. State reset happens only on successful driver return.
- Study notes: link-aware AP state lives in `wdev->links[link_id].ap`, while SSID remains in `wdev->u.ap`.

## `sources/bpf-next/net/wireless/chan.c`
- Purpose: central channel-definition, DFS, regulatory, and usability logic for cfg80211.
- Important symbols: validation path `cfg80211_chandef_valid()`, width conversion `nl80211_chan_width_to_mhz()`, compatibility checks `cfg80211_chandef_compatible()`, usability checks `_cfg80211_chandef_usable()/cfg80211_chandef_usable()`, DFS helpers (`cfg80211_chandef_dfs_required`, `cfg80211_chandef_dfs_usable`, `cfg80211_chandef_dfs_cac_time`), regulatory-beacon checks, and helpers for AP/mesh/monitor code like `wdev_chandef()`.
- Important configuration/data: `for_each_subchan` and `for_each_s1g_subchan` macros drive most wide-channel scans; puncturing validity tables for 80/160/320 MHz are embedded here; 6 GHz center-frequency validation is explicit.
- Dependencies: broad use of `wiphy`, `wireless_dev`, channel flags/capabilities, regulatory helpers, and driver-advertised PHY capabilities (`ht_cap`, `vht_cap`, `eht_cap`, `edmg_cap`).
- Integration role: this file is the policy engine used before almost every channel-sensitive operation in cfg80211, including AP/mesh bring-up, DFS CAC, background radar, and regulatory “can beacon” decisions.
- Risks: many correctness-critical branches depend on width/band-specific rules; puncturing, S1G, EDMG, 6 GHz, 80+80, and 320 MHz all have bespoke validation. Silent capability mismatches can surface as `false` usability rather than clear errors.
- Study notes: follow the layering: structural validity first, then capability usability, then regulatory/DFS constraints. The permissive IR/DFS helpers are the regulatory exception paths.

## `sources/bpf-next/net/wireless/core.c`
- Purpose: cfg80211 core lifecycle/registration/runtime orchestration for wiphys and wireless devices.
- Important symbols: global registries `cfg80211_rdev_list`, `cfg80211_wq`; constructors/destructors `wiphy_new_nm()`, `wiphy_register()`, `wiphy_unregister()`, `cfg80211_dev_free()`; netdev notifier `cfg80211_netdev_notifier_call()`; work plumbing `wiphy_work_queue()/flush()/cancel()` and delayed/hrtimer variants.
- Dependencies: nl80211, sysfs, debugfs, rfkill, regulatory core, RTNL, per-net ops, and many helpers declared in `core.h`. Many code paths require `wiphy` mutex or RTNL discipline.
- Integration role: owns device naming, validation of driver-advertised capabilities, interface registration/unregistration, namespace moves, event/work execution, rfkill shutdown, and module init/exit sequencing.
- Risks: this file coordinates many asynchronous subsystems; ordering around registration, RCU list visibility, work cancellation, and notifier events is subtle. Capability validation in `wiphy_register()` is extensive and rejects inconsistent driver setups early.
- Study notes: `wiphy_register()` is the main admission-control path for drivers; `cfg80211_netdev_notifier_call()` is the main runtime state machine for interface up/down/unregister transitions.

## `sources/bpf-next/net/wireless/core.h`
- Purpose: internal cfg80211 declarations and core data structures shared across `net/wireless` translation units.
- Important symbols: `struct cfg80211_registered_device` is the central runtime object; also defines `cfg80211_event`, `cfg80211_internal_bss`, `cfg80211_cqm_config`, helper macros like `for_each_rdev`, and a large set of internal function prototypes.
- Dependencies: pulls in cfg80211 public headers, workqueue/rfkill/debugfs/list primitives, and `reg.h`.
- Integration role: establishes the internal API boundary for cfg80211 core, MLME, scan, DFS, mesh/IBSS/AP helpers, and work/event processing.
- Risks: this header exposes many mutable internals, so lock-order assumptions (`RTNL`, `wiphy.mtx`, spinlocks, RCU) are critical. `cfg80211_registered_device` layout matters because `wiphy` is last for `wiphy_priv()` style access.
- Study notes: reading this header first helps map where state actually resides: scan state, radar state, work items, registration lists, and per-wdev events.

## `sources/bpf-next/net/wireless/debugfs.c`
- Purpose: cfg80211 debugfs entry implementation plus helpers to run debugfs handlers under wiphy serialization.
- Important symbols: macro-generated readonly file ops (`rts_threshold`, `fragmentation_threshold`, retry limits), `ht40allow_map_read()`, `cfg80211_debugfs_rdev_add()`, and the async helpers `wiphy_locked_debugfs_read()` / `wiphy_locked_debugfs_write()`.
- Dependencies: debugfs, wiphy work queue API from `core.c`, completion synchronization, and channel data in `wiphy->bands`.
- Integration role: exposes driver/wiphy state via debugfs and provides a safe pattern for handlers that must execute while serialized against wiphy state.
- Risks: read/write helpers depend on cancellation hooks and completion ordering; incorrect handler return sizes are checked but still easy to misuse. `ht40allow_map_read()` allocates a single page buffer, so output truncation risk exists for very large channel tables.
- Study notes: the `wiphy_locked_debugfs_*` helpers are reusable patterns for any debugfs access that cannot safely inspect live state from the calling context.

## `sources/bpf-next/net/wireless/debugfs.h`
- Purpose: tiny config-gated declaration wrapper for cfg80211 debugfs support.
- Important symbols: `cfg80211_debugfs_rdev_add()` is either declared or compiled to an inline no-op based on `CONFIG_CFG80211_DEBUGFS`.
- Dependencies: only meaningful with internal cfg80211 types in scope.
- Integration role: lets callers unconditionally invoke debugfs registration without scattered `#ifdef`s.
- Risks: none beyond the usual compile-time feature split.
- Study notes: standard kernel pattern for optional subsystem hooks.

## `sources/bpf-next/net/wireless/ethtool.c`
- Purpose: fills `ethtool_drvinfo` for wireless netdevices.
- Important symbols: `cfg80211_get_drvinfo()` populates `driver`, `version`, `fw_version`, and `bus_info`.
- Dependencies: `wireless_dev`, `wiphy_dev()`, platform driver name, kernel release via `init_utsname()`.
- Integration role: shared helper for drivers that delegate ethtool identification fields to cfg80211.
- Risks: values are informational only; missing driver/firmware strings degrade to `"N/A"`.
- Study notes: extremely small file, mainly a convenience wrapper around existing device metadata.

## `sources/bpf-next/net/wireless/ibss.c`
- Purpose: cfg80211 IBSS/adhoc join/leave state management, plus WEXT compatibility helpers.
- Important symbols: join/leave core is `__cfg80211_join_ibss()`, `cfg80211_leave_ibss()`, `cfg80211_clear_ibss()`, and event path `cfg80211_ibss_joined()` / `__cfg80211_ibss_joined()`. Large `#ifdef CONFIG_CFG80211_WEXT` block handles legacy `iwconfig` flows.
- Dependencies: BSS reference/hold helpers, driver ops `join_ibss`/`leave_ibss`, nl80211 notifications, key upload/deletion, and WEXT event helpers when enabled.
- Integration role: bridges userspace join requests and driver operations, preserving cfg80211’s current BSS reference, channel/SSID state, cached keys, and DFS/QoS side effects.
- Risks: key ownership is subtle: `connect_keys` are transferred into `wdev` and must be freed on failure/leave. WEXT compatibility adds many legacy entry points with repeated leave/rejoin behavior.
- Study notes: `__cfg80211_join_ibss()` also synthesizes default basic rates if userspace omitted them; that default depends on band.

## `sources/bpf-next/net/wireless/mesh.c`
- Purpose: cfg80211 mesh defaults plus join/leave/channel configuration logic.
- Important symbols: exported defaults `default_mesh_config` and `default_mesh_setup`; operational helpers `__cfg80211_join_mesh()`, `cfg80211_set_mesh_channel()`, and `cfg80211_leave_mesh()`.
- Dependencies: driver ops `join_mesh`/`leave_mesh` or special-case `libertas_set_mesh_channel`, channel/regulatory validation from `chan.c`, QoS map reset, DFS scheduling.
- Integration role: normalizes mesh setup, chooses fallback channels/basic rates, enforces security/DFS/regulatory constraints, and stores active mesh ID/chandef/beacon interval in `wireless_dev`.
- Risks: behavior diverges for libertas-only workaround path. Channel fallback picks the first non-`NO_IR`/non-disabled/non-radar channel, which is simple but policy-light.
- Study notes: mesh uses cfg80211 regulatory “can beacon” checks before driver join; defaults embedded here are part of the externally visible mesh behavior if userspace omits fields.

## `sources/bpf-next/net/wireless/michael-mic.c`
- Purpose: TKIP Michael MIC implementation.
- Important symbols: internal state `struct michael_mic_ctx`, block mixer `michael_block()`, pseudo-header setup `michael_mic_hdr()`, exported `michael_mic()`.
- Dependencies: IEEE 802.11 header helpers for DA/SA/TID extraction, rotate/unaligned access helpers.
- Integration role: provides the MIC primitive used by wireless security code for TKIP frames.
- Risks: cryptographic code is compact but brittle; byte order, pseudo-header composition, and padding (`0x5a` then zeros) must match spec exactly. This is legacy security functionality, not modern crypto.
- Study notes: the function processes 32-bit little-endian blocks and appends two final blocks after padding.

## `sources/bpf-next/net/wireless/mlme.c`
- Purpose: cfg80211 MLME plumbing for auth/assoc/deauth/disassoc, management frame registration/dispatch, MIC failure notifications, DFS CAC/radar events, and some MLO-specific validation.
- Important symbols: receive/transmit handlers (`cfg80211_rx_assoc_resp`, `cfg80211_rx_mlme_mgmt`, `cfg80211_tx_mlme_mgmt`), userspace MLME ops (`cfg80211_mlme_auth/assoc/deauth/disassoc/mgmt_tx`), registration machinery (`cfg80211_mlme_register_mgmt`, `cfg80211_rx_mgmt_ext`), DFS/CAC workers, and MLO helpers (`cfg80211_mlme_check_mlo*`, `cfg80211_mlo_reconf_add_done`).
- Dependencies: nl80211 event senders, SME helpers, BSS refcount helpers, driver ops via `rdev_*`, management frame capability masks, cfg80211 workqueue, regulatory/DFS helpers, and optional WEXT MIC failure events.
- Integration role: this is the main bridge between driver-reported MLME events, cfg80211 internal connection state, and userspace notifications; it also owns management-frame subscription matching and radar/CAC event propagation.
- Risks: connection/MLO paths have heavy reference-management requirements for per-link BSS objects. Mgmt registration matching is prefix-based on frame body data and protected by spinlock/RCU-sensitive update flow. DFS/CAC logic is asynchronous and tied to channel state mutation.
- Study notes: there are three distinct concerns interleaved here: connection state machine glue, userspace mgmt frame API, and DFS/radar event handling. The MLO compatibility checks validate ML element consistency across requested links before association.
