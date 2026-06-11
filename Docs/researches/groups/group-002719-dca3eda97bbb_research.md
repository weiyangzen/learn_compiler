## `sources/bpf-next/drivers/net/wireguard/device.c`
Purpose: WireGuard netdevice lifecycle and registration glue: `wg_open`, `wg_stop`, `wg_xmit`, `wg_newlink`, `wg_destruct`, module-global notifier setup, per-netns exit handling. Important symbols: `device_list`, `netdev_ops`, `link_ops`, PM/VM notifiers, `wg_device_init/uninit`.
Dependencies/integration: orchestrates sockets, peer list, queueing, timers, ratelimiter, allowed IP lookup, and rtnetlink/genl registration; `wg_xmit()` is the tunnel ingress path from kernel networking into WireGuard peer selection and staged packet queues. Risks/study notes: heavy lock/RCU interplay (`device_update_lock`, RTNL, `rcu_barrier()`), error-unwind paths in `wg_newlink()`, and `wg_xmit()`’s mixed return/error behavior (`netdev_tx_t` but negative errno-style values on failure paths) are worth tracing.

## `sources/bpf-next/drivers/net/wireguard/device.h`
Purpose: core `wg_device` state definition plus queue helper structs (`multicore_worker`, `crypt_queue`, `prev_queue`). Important fields: socket pointers, `creating_net`, static identity, workqueues, peer/index hash tables, allowed IP trie, update/socket mutexes, peer/device lists, fwmark, listen port.
Dependencies/integration: shared by nearly every WireGuard source file; encodes the object graph that ties sockets, crypto queues, peers, and netdevice state together. Risks/study notes: structure layout matters for concurrency and teardown; `prev_queue.empty` intentionally aliases first members of `struct sk_buff`, so queue semantics depend on that ABI assumption.

## `sources/bpf-next/drivers/net/wireguard/generated/netlink.c`
Purpose: auto-generated generic-netlink policy/ops table from `wireguard.yaml`. Important symbols: `wireguard_wgallowedip_nl_policy`, `wireguard_wgpeer_nl_policy`, per-command device policies, `wireguard_nl_ops`.
Dependencies/integration: consumed by handwritten `netlink.c` via `genl_family.split_ops`; this is the ABI contract for userspace `WG_CMD_GET_DEVICE`/`SET_DEVICE`. Risks/study notes: generated file should not be hand-edited; policy lengths and flag masks are the primary ABI-relevant details.

## `sources/bpf-next/drivers/net/wireguard/generated/netlink.h`
Purpose: declarations for generated netlink policies, ops table, and handwritten command handlers. Important symbols: `wireguard_nl_ops[2]`, `wg_get_device_*`, `wg_set_device_doit`.
Dependencies/integration: bridges generated YNL metadata and handwritten implementation. Risks/study notes: function signatures and array sizes are part of the kernel/userspace control-plane boundary.

## `sources/bpf-next/drivers/net/wireguard/main.c`
Purpose: module init/exit ordering for WireGuard. Important flow: slab init/selftests under `DEBUG`, `wg_noise_init()`, peer/device/genetlink init, then reverse-order teardown.
Dependencies/integration: top-level loader tying together allowedips, peer management, device registration, and genetlink family registration. Risks/study notes: init ordering is intentional because later subsystems depend on earlier allocators and global state; debug selftests can hard-fail module load.

## `sources/bpf-next/drivers/net/wireguard/messages.h`
Purpose: protocol constants and on-wire message layouts for Noise/WireGuard. Important symbols: key/tag lengths, cookie/counter/rekey limits, `message_*` structs, `message_data_len`, `MESSAGE_PADDING_MULTIPLE`, `DATA_PACKET_HEAD_ROOM`, `HANDSHAKE_DSCP`.
Dependencies/integration: shared by crypto, send/receive, socket, and netlink code; defines binary packet ABI. Risks/study notes: structure layout and computed sizes directly affect interoperability; constants such as `MAX_STAGED_PACKETS`, `REJECT_AFTER_MESSAGES`, and timing limits drive both security and queue behavior.

## `sources/bpf-next/drivers/net/wireguard/netlink.c`
Purpose: handwritten generic-netlink control plane for querying and mutating devices/peers/allowed IPs. Important symbols: `lookup_interface`, `get_peer`, `set_allowedip`, `set_peer`, `wg_get_device_*`, `wg_set_device_doit`, `genl_family`.
Dependencies/integration: uses generated policies, peer/allowedip/hash tables, socket endpoint updates, and static identity management to implement userspace configuration. Risks/study notes: device update generation and dump cursors handle partial dumps under mutation; careful secret zeroing (`memzero_explicit`) exists for private/preshared keys; permissions for fwmark/listen port are checked against `creating_net->user_ns`.

## `sources/bpf-next/drivers/net/wireguard/netlink.h`
Purpose: minimal declarations for WireGuard genetlink init/uninit. Integration role: imported by `main.c`.
Study notes: thin header; real ABI surface is in generated netlink files and `uapi/linux/wireguard.h`.

## `sources/bpf-next/drivers/net/wireguard/noise.c`
Purpose: Noise_IKpsk2 handshake and session-key state machine implementation. Important symbols: handshake init constants, `wg_noise_*` APIs, keypair lifecycle, HKDF/HMAC helpers, DH mixing, initiation/response consume/create paths, `wg_noise_handshake_begin_session`.
Dependencies/integration: central crypto engine used by send/receive, peers, device teardown, and timers; depends on index/pubkey lookup tables and protocol constants from `messages.h`. Risks/study notes: lock discipline is strict (`static_identity.lock`, `handshake.lock`, keypair spinlock, RCU); sensitive stack/state is explicitly zeroed; session transitions depend on precise state values and index-hashtable replacement.

## `sources/bpf-next/drivers/net/wireguard/noise.h`
Purpose: definitions for replay counters, symmetric keys, keypair sets, static identity, handshake state, and crypto API declarations. Important fields: `noise_keypairs`’ current/previous/next slots, `noise_handshake.state`, timestamp/chaining/hash buffers.
Dependencies/integration: shared contract between crypto core and transport/control paths. Risks/study notes: comments document which handshake fields are immutable after init; `wg_noise_reset_last_sent_handshake()` embeds retry timing policy.

## `sources/bpf-next/drivers/net/wireguard/peer.c`
Purpose: peer object lifecycle: creation, reference management, teardown, cache init/uninit. Important symbols: `wg_peer_create`, `wg_peer_remove`, `wg_peer_remove_all`, `wg_peer_get_maybe_zero`, `wg_peer_put`.
Dependencies/integration: wires a new peer into handshakes, timers, endpoint cache, NAPI, allowed IPs, pubkey hash table, work items, and staged queues. Risks/study notes: removal is deliberately split into “make dead” then post-`synchronize_net()` cleanup to stop cross-context reference handoff; teardown sequencing around workqueues/NAPI is subtle.

## `sources/bpf-next/drivers/net/wireguard/peer.h`
Purpose: peer and endpoint structure definitions plus lifecycle APIs. Important fields: endpoint/address-source tracking, tx/rx serial queues, staged packets, keypairs, handshake, timers, NAPI, byte counters, persistent keepalive.
Dependencies/integration: shared by nearly all runtime paths. Risks/study notes: `wg_peer_get()` blindly increments refcount while `wg_peer_get_maybe_zero()` is RCU-safe; endpoint union packs IPv4/IPv6 plus chosen source address state used by routing/socket code.

## `sources/bpf-next/drivers/net/wireguard/peerlookup.c`
Purpose: peer lookup tables keyed by static public key and by random 32-bit session/handshake index. Important symbols: `wg_pubkey_hashtable_*`, `wg_index_hashtable_*`, `index_hashtable_entry`.
Dependencies/integration: used by netlink config, handshake consume paths, and data packet decryption lookup. Risks/study notes: lookups rely on RCU plus `wg_peer_get_maybe_zero()`; index insertion is randomized with retry, not constant time, as noted in comments.

## `sources/bpf-next/drivers/net/wireguard/peerlookup.h`
Purpose: declarations and table/entry definitions for peer lookup structures. Important configuration: small fixed-size hash tables (`11` and `13` bits) with TODO comments to move to `rhashtable`.
Dependencies/integration: ABI-internal header used by device, peer, netlink, noise, and receive paths. Study notes: `index_hashtable_type` bitmask distinguishes handshake entries from keypair entries at shared indices.

## `sources/bpf-next/drivers/net/wireguard/queueing.c`
Purpose: queue primitive implementations for per-CPU crypto workers, bounded ptr-ring crypto queues, and the custom multi-producer/single-consumer `prev_queue`. Important symbols: `wg_packet_queue_init/free`, `wg_prev_queue_init/enqueue/dequeue`.
Dependencies/integration: foundational for send/receive parallel crypto and per-peer ordered serialization. Risks/study notes: `prev_queue` depends on `struct sk_buff` member offsets via `BUILD_BUG_ON`; queue correctness is lock-free/minimal-lock and sensitive to memory-ordering helpers.

## `sources/bpf-next/drivers/net/wireguard/queueing.h`
Purpose: queueing API plus packet metadata/control-block definitions and inline scheduling helpers. Important symbols: `PACKET_CB`, `packet_state`, `wg_queue_enqueue_per_device_and_peer`, per-peer tx/rx enqueue helpers, packet scrub helpers, CPU selection helpers.
Dependencies/integration: used by send, receive, socket-facing transmit path, and worker functions. Risks/study notes: packet lifetime relies on extra peer/keypair refs taken before state transitions; inline helpers encode the core ordered-parallel pipeline semantics.

## `sources/bpf-next/drivers/net/wireguard/ratelimiter.c`
Purpose: handshake source-IP token-bucket ratelimiter with GC and global refcounted init. Important symbols: `wg_ratelimiter_allow`, `wg_ratelimiter_init/uninit`, `ratelimiter_entry`, `gc_work`, `PACKETS_PER_SECOND`, `PACKETS_BURSTABLE`.
Dependencies/integration: consulted by cookie/handshake receive path to resist abuse; uses IPv4 and optional IPv6 hash tables keyed by address plus `struct net *`. Risks/study notes: state is global across devices, not per-device; entries are RCU-freed and GC’d once per second; capacity is RAM-derived and exceeded allocation fails closed.

## `sources/bpf-next/drivers/net/wireguard/ratelimiter.h`
Purpose: exported ratelimiter API and debug selftest declaration. Integration role: small interface used by receive/main.
Study notes: behavior details live entirely in `ratelimiter.c`.

## `sources/bpf-next/drivers/net/wireguard/receive.c`
Purpose: inbound packet pipeline from UDP skb to handshake handling or decrypted inner packet delivery. Important symbols: `prepare_skb_header`, `wg_receive_handshake_packet`, `decrypt_packet`, `counter_validate`, `wg_packet_rx_poll`, `wg_packet_decrypt_worker`, `wg_packet_receive`.
Dependencies/integration: consumes socket-delivered packets, ratelimiter/cookie validation, Noise handshake/session state, per-device decrypt queue, per-peer NAPI receive ordering, allowed IP source validation, and timers. Risks/study notes: header trimming/pulling is careful to preserve endpoint info; replay protection and staged key promotion happen on receive; bad packets increment specific netdevice stats and are dropped after validation stages.

## `sources/bpf-next/drivers/net/wireguard/selftest/allowedips.c`
Purpose: `DEBUG`-only selftests for the allowed IP trie, including deterministic cases, removal semantics, list export checks, optional graphviz output, and expensive randomized differential testing against a naive implementation. Important symbols: `wg_allowedips_selftest`, helper macros `insert/remove/test`.
Dependencies/integration: validates code not shown here (`allowedips.*`) but uses visible peer list linkage and refcount expectations. Risks/study notes: randomized mode is intentionally slow and opt-in; tests document expected mask normalization, longest-prefix behavior, and peer-linked allowedips enumeration.

## `sources/bpf-next/drivers/net/wireguard/selftest/counter.c`
Purpose: `DEBUG`-only replay-counter selftest for `counter_validate()`. Important content: exhaustive fixed cases around window edges and `REJECT_AFTER_MESSAGES`.
Dependencies/integration: directly exercises receive-path replay logic. Study notes: useful as executable specification of RFC6479-style bitmap acceptance rules.

## `sources/bpf-next/drivers/net/wireguard/selftest/ratelimiter.c`
Purpose: `DEBUG`-only selftests for ratelimiter timing, refcounted init/uninit, and max-capacity behavior. Important symbols: `expected_results`, `timings_test`, `capacity_test`, `wg_ratelimiter_selftest`.
Dependencies/integration: reaches into `ratelimiter.c` internals because it is included from that C file. Risks/study notes: timing tests deliberately skip under KASAN/UBSAN and retry on scheduler jitter; this is implementation-coupled, not a stable external test harness.

## `sources/bpf-next/drivers/net/wireguard/send.c`
Purpose: outbound packet pipeline from staged inner skbs to handshake packets or encrypted UDP payloads. Important symbols: handshake send helpers, `encrypt_packet`, `wg_packet_send_keepalive`, tx/encrypt workers, `wg_packet_send_staged_packets`.
Dependencies/integration: uses Noise session keys, timers, socket send helpers, queueing pipeline, and per-peer staged packet queue fed by `device.c` xmit and keepalive logic. Risks/study notes: nonce allocation and `sending.is_valid` gating are central correctness points; if keys are absent/expired packets are requeued and a handshake is triggered rather than silently dropped.

## `sources/bpf-next/drivers/net/wireguard/socket.c`
Purpose: UDP socket setup, reinit, send, receive callback, endpoint extraction/update, and route-cache handling for IPv4/IPv6. Important symbols: `send4`, `send6`, `wg_socket_init/reinit`, `wg_socket_send_*`, `wg_socket_endpoint_from_skb`, `wg_receive`.
Dependencies/integration: boundary with kernel UDP tunnel APIs; receive callback hands skbs into `wg_packet_receive`, send helpers are used by handshake/data/control replies. Risks/study notes: endpoint source-address cache invalidation is important when routes/fwmark/listen port change; socket replacement relies on RCU + `synchronize_net()` before freeing old sockets.

## `sources/bpf-next/drivers/net/wireguard/socket.h`
Purpose: socket API declarations plus debug logging macro that formats skb endpoints. Dependencies/integration: imported widely by send/receive/device/netlink.
Study notes: `net_dbg_skb_ratelimited` is conditionally compiled, so diagnostics differ materially between debug and non-debug builds.

## `sources/bpf-next/drivers/net/wireguard/timers.c`
Purpose: peer timer state machine for retransmits, keepalives, session expiry cleanup, and persistent keepalive scheduling. Important symbols: timer callbacks, `wg_timers_*` event APIs, queued zero-key work.
Dependencies/integration: invoked by send/receive and peer teardown; manipulates handshake retry logic, staged packet purge, endpoint source clearing, and key material clearing. Risks/study notes: policy is encoded here rather than crypto code; timers only arm when device is running and peer is live.

## `sources/bpf-next/drivers/net/wireguard/timers.h`
Purpose: timer API declarations and `wg_birthdate_has_expired()` helper. Integration role: common timing predicate used by send, receive, timers, and handshake retry logic.
Study notes: helper uses signed comparison against coarse boottime to tolerate wrap semantics.

## `sources/bpf-next/drivers/net/wireguard/version.h`
Purpose: single-source module version string, `WIREGUARD_VERSION "1.0.0"`. Integration role: used by module metadata/logging.
Study notes: trivial header, but version string is visible to userspace and build metadata.

## `sources/bpf-next/drivers/net/wireless/Kconfig`
Purpose: top-level wireless LAN menu and subdirectory inclusion list. Important config: `menuconfig WLAN`, depends on `NET` and `!S390`, selects `WIRELESS`, sources vendor Kconfigs and `virtual/`.
Dependencies/integration: build-time entry point for wireless driver families including `admtek`. Risks/study notes: this file only gates visibility/selection; it does not itself enable specific hardware drivers.

## `sources/bpf-next/drivers/net/wireless/Makefile`
Purpose: top-level wireless driver build dispatch by vendor config symbols. Important config: `obj-$(CONFIG_WLAN_VENDOR_*) += ...`, plus `virtual/` under `CONFIG_WLAN`.
Dependencies/integration: ties Kconfig selections to subdirectory compilation. Study notes: `admtek/` is only built when `CONFIG_WLAN_VENDOR_ADMTEK` is enabled.

## `sources/bpf-next/drivers/net/wireless/admtek/Kconfig`
Purpose: vendor menu and device option for ADMtek hardware. Important config: `WLAN_VENDOR_ADMTEK`, `ADM8211` tristate depending on `MAC80211 && PCI`, selecting `CRC32` and `EEPROM_93CX6`.
Dependencies/integration: build-time contract for `adm8211.c`. Risks/study notes: driver support is narrowly for ADM8211-family 802.11b PCI/CardBus hardware; help text notes same retail model numbers may hide other chipsets.

## `sources/bpf-next/drivers/net/wireless/admtek/Makefile`
Purpose: compile `adm8211.o` when `CONFIG_ADM8211` is set. Integration role: direct build hook from admtek Kconfig.
Study notes: no extra composition or helper objects; all logic lives in one large C file.

## `sources/bpf-next/drivers/net/wireless/admtek/adm8211.c`
Purpose: full mac80211 PCI driver for ADM8211 802.11b hardware: EEPROM parsing, RF/BBP programming, DMA ring management, IRQ handling, TX/RX path, mac80211 ops, PCI probe/remove. Important symbols: module params `tx_ring_size`/`rx_ring_size`, `adm8211_read_eeprom`, `adm8211_hw_init/reset`, `adm8211_interrupt_{rci,tci}`, `adm8211_rf_set_channel`, `adm8211_tx`, `adm8211_start/stop`, `adm8211_probe/remove`, `adm8211_ops`.
Dependencies/integration: sits in the legacy wireless stack via mac80211 and PCI APIs, with hardware register access abstracted by `adm8211.h` macros/types not shown here; build/config is controlled by `CONFIG_ADM8211`. Risks/study notes: large register-sequencing file with revision-specific behavior, transceiver/BBP-specific init tables, and manual DMA ring ownership handling; EEPROM-derived RF/BBP type fallback logic and many magic register values are the main reverse-engineering hotspots.
