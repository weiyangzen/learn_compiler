## `sources/bpf-next/net/batman-adv/tvlv.c`
- Purpose: Implements batman-adv TVLV lifecycle, including registration/unregistration of outbound OGM-attached TVLV containers, registration of inbound handlers, parsing of incoming TVLV streams, and unicast TVLV packet emission.
- Important symbols: `batadv_tvlv_container_register/unregister`, `batadv_tvlv_container_ogm_append`, `batadv_tvlv_containers_process`, `batadv_tvlv_handler_register/unregister`, `batadv_tvlv_unicast_send`; internal helpers use `kref`, `RCU`, `spin_lock_bh`, and `struct batadv_tvlv_hdr`.
- Dependencies: `batadv_priv->tvlv` lists/locks from `types.h`; packet layouts from `uapi/linux/batadv_packet.h`; routing lookup via `batadv_orig_hash_find`; egress via `batadv_send_skb_to_orig`.
- Integration role: This is the dispatch/mux layer for batman-adv extension payloads. Outbound OGM assembly copies all registered containers into the packet buffer; inbound OGM/unicast/mcast traffic is parsed and dispatched to a matching `(type, version)` handler.
- Risks: Handler lookup uses RCU plus refcounts correctly, but `tvlv_handler->flags` is mutated during OGM processing without obvious locking, so correctness depends on expected execution context. `batadv_tvlv_realloc_packet_buff()` always reallocates instead of resizing in place, so callers must preserve only `packet_min_len`. Malformed TVLV streams stop parsing on truncated element length.
- Study notes: The double `put()` after list removal is intentional: one ref for lookup/list access and one persistent list ownership ref. OGM handlers can opt into “called even if missing” semantics via `BATADV_TVLV_HANDLER_OGM_CIFNOTFND`, implemented by the post-parse scan resetting `BATADV_TVLV_HANDLER_OGM_CALLED`.

## `sources/bpf-next/net/batman-adv/tvlv.h`
- Purpose: Public interface for the batman-adv TVLV subsystem.
- Important symbols: API surface for container registration/appending, OGM receive, handler registration, generic processing, and TVLV unicast send.
- Dependencies: `struct batadv_priv`, `struct batadv_orig_node`, `struct sk_buff`, and batman packet structs.
- Integration role: Declares the contract used by other batman-adv subsystems that want to publish or consume TVLV extensions.
- Risks: Header exposes raw callback signatures and untyped `void *tvlv_value`; payload interpretation and bounds discipline are entirely caller-defined.
- Study notes: `batadv_tvlv_containers_process()` is the generic parser; `batadv_tvlv_ogm_receive()` is a thin OGM-specific wrapper.

## `sources/bpf-next/net/batman-adv/types.h`
- Purpose: Central type/enum/state definition header for batman-adv, including core mesh objects, per-feature private state, and TVLV-related structs.
- Important symbols/configuration: `struct batadv_priv`, `struct batadv_orig_node`, `struct batadv_hard_iface`, `struct batadv_priv_tvlv`, `struct batadv_tvlv_container`, `struct batadv_tvlv_handler`, and `enum batadv_tvlv_handler_flags`. Many sections are feature-gated by `CONFIG_BATMAN_ADV_*`.
- Dependencies: Linux kernel list/RCU/atomic/workqueue/netdevice primitives and `uapi/linux/batadv_packet.h`.
- Integration role: Defines shared ABI/layout within the batman-adv module. The TVLV code specifically relies on `batadv_priv_tvlv` list heads/locks and the handler/container object layouts here.
- Risks: Large shared header means layout changes ripple widely. TVLV handler flags combine policy bits and transient runtime state (`OGM_CALLED`) in one field, which increases coupling to parser behavior.
- Study notes: `struct batadv_tvlv_container` stores payload inline after the struct; code in `tvlv.c` depends on `tvlv + 1` addressing that trailing storage. `struct batadv_tvlv_handler` is RCU-freed, matching handler-list traversal style.

## `sources/bpf-next/net/bluetooth/6lowpan.c`
- Purpose: Bluetooth LE 6LoWPAN network driver bridging IPv6/6LoWPAN packets to L2CAP IPSP channels and exposing a virtual `bt%d` netdevice per HCI device.
- Important symbols: `struct lowpan_peer`, `struct lowpan_btle_dev`, `bt_xmit`, `recv_pkt`, `setup_header`, `chan_ready_cb`, `chan_close_cb`, debugfs controls `6lowpan_enable` and `6lowpan_control`.
- Dependencies: Bluetooth core/L2CAP/HCI, generic 6LoWPAN compression helpers, IPv6 routing/neighbour APIs, netdevice notifier/debugfs infrastructure.
- Integration role: Sits between the Bluetooth L2CAP channel layer and Linux networking stack. It manages peer discovery per HCI device, creates virtual netdevices, compresses outbound IPv6, decompresses inbound 6LoWPAN/IPHC, and handles control-plane connect/disconnect via debugfs.
- Risks: Concurrency is complex: global device list uses RCU plus `devices_lock`; close/remove paths mix L2CAP refs, RCU deletion, workqueues, and notifier-based netdev teardown. Debugfs control parsing preserves historical disconnect address-type quirk explicitly. Multicast send clones per peer and can partially fail.
- Study notes: `lowpan_cb(skb)` stores per-packet routing/channel metadata in `skb->cb`. `setup_header()` selects direct peer vs gateway/nexthop before compression. `disconnect_all_peers()` copies channel refs out under lock to avoid lock-order problems with `l2cap_chan_close()`.

## `sources/bpf-next/net/bluetooth/Kconfig`
- Purpose: Top-level Bluetooth subsystem configuration menu.
- Important symbols/configuration: `BT`, `BT_BREDR`, `BT_LE`, `BT_6LOWPAN`, `BT_DEBUGFS`, `BT_SELFTEST`, `BT_MSFTEXT`, `BT_AOSPEXT`, plus subdirectory `source` inclusions.
- Dependencies: Depends on kernel config symbols such as `RFKILL`, `LEDS_CLASS`, `DEBUG_FS`, `6LOWPAN`.
- Integration role: Governs which Bluetooth components compile and which crypto/utility symbols are selected. `BT_6LOWPAN` directly controls inclusion of `6lowpan.c`.
- Risks: Feature availability changes substantially with config; code readers must track `IS_ENABLED` and `#ifdef` paths elsewhere.
- Study notes: `BT_6LOWPAN` requires both `BT_LE` and global `6LOWPAN`, so the network driver is not purely Bluetooth-local.

## `sources/bpf-next/net/bluetooth/Makefile`
- Purpose: Bluetooth subsystem build composition.
- Important symbols/configuration: `obj-$(CONFIG_BT) += bluetooth.o`, `obj-$(CONFIG_BT_6LOWPAN) += bluetooth_6lowpan.o`, and conditional object lists for optional features.
- Dependencies: Kconfig symbols drive object inclusion.
- Integration role: Defines the final module/object boundaries: core Bluetooth is aggregated into `bluetooth.o`; 6LoWPAN builds as separate `bluetooth_6lowpan.o`.
- Risks: Feature-specific source may compile only under certain configs; missing symbol issues are often configuration-driven here.
- Study notes: `aosp.o`, `coredump.o`, `eir.o`, `ecdh_helper.o`, and codec support all land in core `bluetooth.o` when enabled.

## `sources/bpf-next/net/bluetooth/af_bluetooth.c`
- Purpose: Core AF_BLUETOOTH socket family implementation and shared socket helpers for protocol modules.
- Important symbols: `bt_sock_register/unregister`, `bt_sock_create`, `bt_sock_alloc`, accept-queue helpers, `bt_sock_recvmsg`, `bt_sock_stream_recvmsg`, `bt_sock_poll`, `bt_sock_ioctl`, procfs/debugfs/sysfs/module init paths.
- Dependencies: Generic socket layer, procfs/debugfs, HCI/L2CAP/SCO/MGMT init routines, optional LEDs and selftest hooks.
- Integration role: Central broker for Bluetooth protocol families. Protocol modules register per-protocol `create` ops; this file handles family registration, shared locking classes, receive/poll/ioctl helpers, `/proc/net` exposure, and subsystem init/exit ordering.
- Risks: `bt_sock_create()` only supports `init_net`; Bluetooth sockets are intentionally not namespaced here. Accept queue manipulation is lock-sensitive and carefully handles racing unlink/free cases. Init ordering matters because higher layers depend on HCI/L2CAP availability.
- Study notes: The protocol dispatch table `bt_proto[]` is runtime-extensible. `bt_sock_reclassify_lock()` assigns protocol-specific lockdep classes, which is important for avoiding false lock inversion reports across Bluetooth socket types.

## `sources/bpf-next/net/bluetooth/aosp.c`
- Purpose: Implements Android AOSP vendor extension probing and Bluetooth Quality Report (BQR) enable/disable control.
- Important symbols: `aosp_do_open`, `aosp_do_close`, `aosp_has_quality_report`, `aosp_set_quality_report`; wire structs `aosp_rp_le_get_vendor_capa` and `aosp_bqr_cp`.
- Dependencies: HCI synchronous command helpers and `struct hci_dev` capability flags/fields.
- Integration role: On controller open, queries vendor capabilities and sets `hdev->aosp_quality_report` if supported; later provides a small policy API to toggle BQR through vendor opcodes.
- Risks: Capability struct versioning is length-sensitive; code guards old/short replies but relies on packed struct layout and vendor-specific opcodes. `event_mask` and interval are written as native-endian fields in a packed struct, so correctness depends on expected command encoding and host endianness assumptions in surrounding HCI command path.
- Study notes: Version numbers are treated as decimal-like `v0.98` encoded in a `u16`, not semantic version parsing. Older AOSP capability versions are tolerated but partially unsupported.

## `sources/bpf-next/net/bluetooth/aosp.h`
- Purpose: Optional public interface for AOSP extension support.
- Important symbols/configuration: Real declarations under `CONFIG_BT_AOSPEXT`; inline no-op/`-EOPNOTSUPP` stubs otherwise.
- Dependencies: `struct hci_dev`, config gating.
- Integration role: Lets the rest of Bluetooth core call AOSP hooks without scattering `#ifdef`s.
- Risks: Callers must tolerate stubs returning unsupported when feature is disabled.
- Study notes: This is a standard kernel optional-feature header pattern.

## `sources/bpf-next/net/bluetooth/bnep/Kconfig`
- Purpose: Build-time configuration for Bluetooth Network Encapsulation Protocol support and optional filters.
- Important symbols/configuration: `BT_BNEP`, `BT_BNEP_MC_FILTER`, `BT_BNEP_PROTO_FILTER`.
- Dependencies: `BT_BREDR`; selects `CRC32`.
- Integration role: Controls whether PAN/BNEP support exists and whether multicast/protocol filter control messages are implemented.
- Risks: Behavior in `core.c`/`netdev.c` changes materially with filter configs; unsupported requests are answered differently.
- Study notes: Filter features are optional rather than always-on, matching BNEP control-plane negotiation behavior.

## `sources/bpf-next/net/bluetooth/bnep/Makefile`
- Purpose: Build rules for the BNEP submodule.
- Important symbols: `bnep-objs := core.o sock.o netdev.o`.
- Dependencies: `CONFIG_BT_BNEP`.
- Integration role: Packages data-plane, socket-control, and netdevice pieces into one `bnep.o`.
- Risks: None beyond config-driven inclusion.
- Study notes: Clean separation aligns with protocol core vs control socket vs netdevice implementation.

## `sources/bpf-next/net/bluetooth/bnep/bnep.h`
- Purpose: Shared protocol definitions, ioctl ABI, session struct, and internal helper declarations for BNEP.
- Important symbols: packet/control constants, `struct bnep_session`, ioctl request structs (`bnep_connadd_req`, `bnep_conninfo`, etc.), `bnep_mc_hash()`.
- Dependencies: Bluetooth core types, CRC32, Ethernet constants.
- Integration role: Defines both kernel-internal contracts across BNEP source files and user-visible ioctl layouts.
- Risks: Ioctl structs are ABI-sensitive. `struct bnep_session` mixes network/device/socket/task state and is used as `netdev_priv`, so layout stability matters across BNEP source files.
- Study notes: The protocol supports control extension frames, compressed Ethernet headers, and optional multicast/protocol filtering negotiated over control messages.

## `sources/bpf-next/net/bluetooth/bnep/core.c`
- Purpose: Main BNEP session engine: session lifecycle, control-message handling, frame RX/TX translation, connection add/delete/info APIs, and module init.
- Important symbols: `bnep_add_connection`, `bnep_del_connection`, `bnep_rx_frame`, `bnep_tx_frame`, `bnep_session` kthread, filter handlers `bnep_ctrl_set_netfilter`/`bnep_ctrl_set_mcfilter`.
- Dependencies: BNEP socket layer, netdevice layer, L2CAP-backed connected sockets, optional filter configs.
- Integration role: Converts between Ethernet frames and BNEP packets on a per-session kernel thread. Also backs the ioctl control plane exposed by `sock.c`.
- Risks: Session concurrency depends on `bnep_session_sem`, socket queues, and a dedicated kthread per session. RX parsing is length-sensitive and manually pulls variable-format frames/extensions. TX path frees skb regardless of send result. Session teardown sets `sk_err = EUNATCH` to wake user space, which is a policy choice callers must understand.
- Study notes: Address orientation in `s->eh` is intentionally “RX perspective”, so TX compression checks look inverted at first glance. `BNEP_SETUP_RESPONSE` and `BNEP_SETUP_RSP_SENT` bits gate one-time setup success responses.

## `sources/bpf-next/net/bluetooth/bnep/netdev.c`
- Purpose: Exposes each BNEP session as a Linux Ethernet-like netdevice and implements TX-side filtering/queueing.
- Important symbols: `bnep_net_xmit`, `bnep_net_set_mc_list`, `bnep_net_proto_filter`, `bnep_net_mc_filter`, `bnep_net_setup`.
- Dependencies: `struct bnep_session` in `netdev_priv`, optional multicast/protocol filter configs, generic Ethernet netdevice helpers.
- Integration role: Network stack entry point for outbound traffic. Applies local filter policy, queues skbs onto the session socket write queue, and programs remote multicast filters using BNEP control frames when local RX mode changes.
- Risks: Actual transport send is deferred to the session kthread; queue backpressure is coarse (`BNEP_TX_QUEUE_LEN`). Multicast filter programming truncates to `BNEP_MAX_MULTICAST_FILTERS` and does not coalesce ranges.
- Study notes: `ndo_set_rx_mode` triggers remote filter updates, which is unusual compared with ordinary hardware netdevices but matches BNEP’s control channel design.

## `sources/bpf-next/net/bluetooth/bnep/sock.c`
- Purpose: Control socket family for BNEP management ioctls.
- Important symbols: `bnep_sock_create`, `do_bnep_sock_ioctl`, compat handler, `bnep_sock_init/cleanup`.
- Dependencies: AF_BLUETOOTH core helpers from `af_bluetooth.c`, BNEP core APIs, procfs support.
- Integration role: Registers `BTPROTO_BNEP`, creates raw control sockets, and translates ioctls into session management operations like add/delete/list/info.
- Risks: `BNEPCONNADD` transfers ownership expectations around the looked-up connected socket; on success the reference is intentionally not dropped here because the session keeps it. Compat ioctl has a custom path only for `BNEPGETCONNLIST`.
- Study notes: This is not the packet data plane; it is an admin/control endpoint for user space PAN managers.

## `sources/bpf-next/net/bluetooth/coredump.c`
- Purpose: Bluetooth controller devcoredump state machine and buffering logic.
- Important symbols: `hci_devcd_register`, `hci_devcd_init`, `hci_devcd_append`, `hci_devcd_append_pattern`, `hci_devcd_complete`, `hci_devcd_abort`, `hci_devcd_rx`, `hci_devcd_timeout`.
- Dependencies: `struct hci_dev` dump sub-structure, workqueues, skb queues, `dev_coredumpv`, diagnostic receive hook `hci_recv_diag`.
- Integration role: Provides a generic controller-dump framework for HCI drivers: driver registers callbacks, then queues init/data/pattern/complete/abort packets into a workqueue-driven state machine that emits a devcoredump and a diagnostic copy.
- Risks: Buffer sizing is fixed from the initial declared dump size; later copy/memset failures only log debug and continue. State transitions rely on callers serializing through the provided queue/work model. Timeout path cancels RX work and emits partial data.
- Study notes: The design intentionally decouples driver callbacks from dump-state mutation; most public APIs just enqueue typed skbs. The header text in the dump buffer is rewritten with the current state.

## `sources/bpf-next/net/bluetooth/ecdh_helper.c`
- Purpose: Wraps kernel KPP/ECDH APIs for Bluetooth SMP-style key generation and shared-secret computation with endian conversion.
- Important symbols: `compute_ecdh_secret`, `set_ecdh_privkey`, `generate_ecdh_public_key`, `generate_ecdh_keys`, helper `swap_digits`.
- Dependencies: `crypto/kpp`, `crypto/ecdh`, scatterlists, async crypto wait helpers.
- Integration role: Normalizes between the crypto subsystem’s big-endian/internal representation and Bluetooth SMP’s little-endian 32-byte private/public/shared key format.
- Risks: `swap_digits` casts byte arrays to `u64 *`, so alignment assumptions matter; on common kernel allocations this is usually fine, but the function is endian/word-size sensitive by design. Error logging uses `pr_err` directly rather than Bluetooth-specific logging.
- Study notes: Public keys are 64 bytes split into X/Y 32-byte coordinates; both coordinates are byte-swapped wordwise before/after crypto operations.

## `sources/bpf-next/net/bluetooth/ecdh_helper.h`
- Purpose: Public declarations for Bluetooth ECDH helper wrappers.
- Important symbols: prototypes for secret generation, private-key setup, public-key generation, and full keypair generation.
- Dependencies: `struct crypto_kpp`, fixed-size key buffers.
- Integration role: Shared helper header for SMP or other Bluetooth crypto consumers.
- Risks: API assumes exact buffer sizes and Bluetooth-specific endianness conventions, but the header itself does not document that beyond names.
- Study notes: Small surface area; behavior details live entirely in the `.c` file.

## `sources/bpf-next/net/bluetooth/eir.c`
- Purpose: Builds and parses Bluetooth EIR/AD payloads for inquiry, advertising, scan response, and periodic advertising data.
- Important symbols: `eir_create`, `eir_create_adv_data`, `eir_create_scan_rsp`, `eir_create_per_adv_data`, `eir_append_local_name`, `eir_append_appearance`, `eir_append_service_data`, `eir_get_service_data`.
- Dependencies: `struct hci_dev`, UUID list on the device, MGMT advertising flags, helper inline builders/parsers from `eir.h`.
- Integration role: Centralizes encoding policy for names, appearance, tx power, device ID, UUID lists, and instance-specific advertising payload composition.
- Risks: Space management is manual; callers must provide adequate buffers and sizes. UUID list generation truncates by downgrading “all” to “some” when space runs out. Behavior differs between legacy/global and per-instance advertising paths.
- Study notes: `eir_create_adv_data()` avoids duplicating the Flags AD field if instance data already includes one. `eir_get_service_data()` iterates over all service-data fields of a specific UUID, not just the first AD match.

## `sources/bpf-next/net/bluetooth/eir.h`
- Purpose: EIR/AD helper declarations and inline append/parse utilities.
- Important symbols: `eir_precalc_len`, `eir_append_data`, `eir_append_le16`, `eir_skb_put_data`, `eir_get_data`, plus public creators/getters.
- Dependencies: unaligned access helpers, `struct sk_buff`.
- Integration role: Shared low-level encoding/decoding utilities used by Bluetooth advertising/EIR code.
- Risks: Callers must enforce buffer sizing; most inline helpers do raw writes with no bounds checks. `eir_get_data()` stops on malformed/truncated fields silently by returning `NULL`.
- Study notes: `eir_skb_put_data()` includes a `WARN_ON` for oversized field length but still writes into the skb.

## `sources/bpf-next/net/bluetooth/hci_codec.c`
- Purpose: Reads controller-supported codec and codec-capability information via HCI commands and stores results in `hdev->local_codecs`.
- Important symbols: `hci_read_supported_codecs`, `hci_read_supported_codecs_v2`, `hci_codec_list_clear`, internal `hci_read_codec_capabilities`, `hci_codec_list_add`.
- Dependencies: synchronous HCI command helpers, codec-related HCI response structs, `struct codec_list` and `hdev->local_codecs` defined elsewhere.
- Integration role: Populates controller audio capability metadata for later use by higher Bluetooth audio/control paths.
- Risks: Parsing is heavily length-dependent and manually advances through flex-array payloads; malformed controller responses are dropped silently except for high-level command failure logs. Capability enumeration loops over transport bitmasks and can add entries without caps if the capability command is unsupported.
- Study notes: Standard codecs and vendor codecs are handled separately; vendor codecs use `id == 0xFF` plus `cid`/`vid`. Capability data is stored verbatim after a small metadata header.

## `sources/bpf-next/net/bluetooth/hci_codec.h`
- Purpose: Public declarations for codec discovery helpers.
- Important symbols: `hci_read_supported_codecs`, `hci_read_supported_codecs_v2`, `hci_codec_list_clear`.
- Dependencies: `struct hci_dev`, codec list type usage through caller-owned list heads.
- Integration role: Minimal interface layer for the codec-discovery implementation.
- Risks: None in the header itself; it exposes only lifecycle/discovery entry points.
- Study notes: `v2` support is separate rather than folded into one function, implying callers choose based on controller feature support elsewhere.
