## `sources/bpf-next/net/mac802154/llsec.c`
- Purpose: IEEE 802.15.4 link-layer security state management plus encrypt/decrypt paths for data/beacon frames.
- Important symbols: `mac802154_llsec_init/destroy`, `mac802154_llsec_{get,set}_params`, key/device/seclevel CRUD, `mac802154_llsec_encrypt`, `mac802154_llsec_decrypt`; helpers split state into keys, devices, device-keys, and per-frame security policy.
- Dependencies: Linux crypto API (`ccm(aes)`, `ctr(aes)`), `sk_buff`, 802.15.4 header helpers, RCU lists/hash tables, `rwlock_t` for params, per-device `spinlock_t` for replay state.
- Integration role: TX path (`tx.c`) calls `mac802154_llsec_encrypt`; RX path (`rx.c`) calls `mac802154_llsec_decrypt`; `mib.c` serializes management mutations via `sec_mtx`.
- Risks: mixed RCU/lock/spinlock lifetime rules are subtle; replay protection depends on `frame_counter` and per-device key mode; frame-counter code mixes BE storage with LE-on-wire conversion and is easy to misread; only some frame types are supported (`DATA`, `BEACON` on TX, MAC command security mostly TODO/limited).
- Study notes: key lookup matches both key-id mode and allowed frame types; authenticated modes use AEAD CCM with auth sizes 4/8/16 while pure ENC uses CTR; device lookup supports short and extended address indexes.

## `sources/bpf-next/net/mac802154/llsec.h`
- Purpose: internal LLSEC object model and exported function surface for the mac802154 subsystem.
- Important symbols: `struct mac802154_llsec`, wrapper structs for key/device/device_key/seclevel, and public CRUD/encrypt/decrypt prototypes.
- Dependencies: kernel slab/hashtable/kref/spinlock infrastructure plus `af_ieee802154` and `ieee802154_netdev` types.
- Integration role: shared internal header for `llsec.c` and management/tx/rx call sites.
- Risks: comments make locking contract explicit only for `params`; all table mutation safety relies on external callers following mutex/RCU conventions.
- Study notes: `mac802154_llsec` stores params + visible PIB-style tables + two device hash tables for short and long address lookup.

## `sources/bpf-next/net/mac802154/mac_cmd.c`
- Purpose: glue MLME operations to mac802154 core, especially start request, MAC parameter access, and LLSEC ops exposure.
- Important symbols: `mac802154_mlme_start_req`, `mac802154_set/get_mac_params`, static `mac802154_llsec_ops`, exported `mac802154_mlme_wpan`.
- Dependencies: cfg802154/mac802154 interfaces, driver ops (`drv_set_*`), `mib.c` security parameter wrappers.
- Integration role: userspace/MLME control flows enter here to update PHY/MAC state and reach LLSEC table operations.
- Risks: PHY fields are written before driver callbacks succeed; partial updates can leave software state ahead of hardware if a later callback fails.
- Study notes: `start_req` also seeds LLSEC params with PAN ID, device HW address, and coordinator addresses.

## `sources/bpf-next/net/mac802154/main.c`
- Purpose: core subsystem lifecycle for ieee802154 hardware objects, workqueues/tasklet setup, PHY timing configuration, and registration/unregistration.
- Important symbols: `ieee802154_alloc_hw`, `ieee802154_register_hw`, `ieee802154_unregister_hw`, `ieee802154_configure_durations`, tasklet handler.
- Dependencies: `wpan_phy_*`, netdevice/cfg802154 interfaces, workers defined elsewhere (`scan`, `beacon`, RX MAC command, sync TX).
- Integration role: foundation for drivers implementing `struct ieee802154_ops`; alloc/register wires them into the stack and creates the default `wpan%d` interface.
- Risks: registration/unregistration ordering is nontrivial; tasklet/workqueue concurrency must match driver IRQ behavior; symbol duration defaults may stay unset until configured.
- Study notes: duration calculation is page/channel specific and drives SIFS/LIFS timing; unsupported CSMA/frame-retry capabilities are clamped to fixed defaults at registration.

## `sources/bpf-next/net/mac802154/mib.c`
- Purpose: netdevice-facing wrappers around LLSEC state and channel-setting operations.
- Important symbols: `mac802154_dev_set_page_channel`, `mac802154_{get,set}_params`, `{add,del}_{key,dev,devkey,seclevel}`, table lock/get/unlock helpers.
- Dependencies: `IEEE802154_DEV_TO_SUB_IF`, `driver-ops.h`, `llsec.c`; serializes through `sdata->sec_mtx`.
- Integration role: this is the boundary used by MLME/cfg802154 code to mutate or inspect the per-interface security PIB.
- Risks: wrappers assume `ARPHRD_IEEE802154` and use `BUG_ON`; misuse is fatal rather than recoverable.
- Study notes: `get_table` returns the live internal LLSEC table pointer and requires caller-managed `lock_table`/`unlock_table`.

## `sources/bpf-next/net/mac802154/rx.c`
- Purpose: receive-side parsing, filtering, LLSEC decryption, control-frame dispatch, and delivery to data sockets or monitor interfaces.
- Important symbols: `ieee802154_rx`, `ieee802154_rx_irqsafe`, `ieee802154_subif_frame`, beacon/MAC-command workers, `ieee802154_parse_frame_start`.
- Dependencies: CRC-CCITT, MAC header helpers, LLSEC decryptor, scanning/association helpers, interface lists under RCU.
- Integration role: IRQ-safe RX queues into a tasklet, then fan-out clones packets to active subinterfaces and monitors with filtering based on mode/state.
- Risks: comment notes decrypted payload is exposed while MAC security fields remain in header; queued beacon/MAC-command lists are simple linked lists with worker-driven draining, so backpressure/ordering deserve attention.
- Study notes: software FCS validation happens only when hardware filtering is disabled; beacon frames during scan and MAC commands are copied into async work items, while DATA frames go straight to `netif_receive_skb`.

## `sources/bpf-next/net/mac802154/scan.c`
- Purpose: active/passive scan orchestration, beacon request transmission, beaconing, and association/disassociation management.
- Important symbols: `mac802154_trigger_scan_locked`, `mac802154_scan_worker`, `mac802154_process_beacon`, `mac802154_send_beacons_locked`, association/disassociation send/process helpers.
- Dependencies: driver ops for stop/start/channel set, MLME TX helpers, cfg802154 scan/beacon notifications, RCU-held scan/beacon request pointers.
- Integration role: drives channel hopping and asynchronous MLME management flows on the MAC workqueue.
- Risks: scan/beacon workers mix RTNL, RCU, delayed work, and device state checks; cleanup correctness is central because scan abort and completion come from different contexts.
- Study notes: active scan fabricates a broadcast beacon request frame; association response handling uses completions and local state (`assoc_done`, `assoc_status`, `assoc_addr`) for sync wait semantics.

## `sources/bpf-next/net/mac802154/trace.c`
- Purpose: tracepoint definition TU for mac802154.
- Important symbols: `CREATE_TRACE_POINTS` include path.
- Dependencies: `trace.h`, cfg802154, driver ops; disabled under `__CHECKER__`.
- Integration role: emits compiled tracepoint definitions referenced by driver/core code.
- Risks: none beyond standard tracepoint header/definition coupling.
- Study notes: almost all detail lives in `trace.h`.

## `sources/bpf-next/net/mac802154/trace.h`
- Purpose: trace event schema for driver callbacks and scan events.
- Important symbols: event classes `local_only_evt4`, concrete events like `802154_drv_set_channel`, `802154_drv_set_tx_power`, `802154_scan_event`.
- Dependencies: tracepoint macros, mac802154 internal types, `wpan_phy_name`.
- Integration role: standardized observability for driver operations and scan discovery.
- Risks: event payloads are lean; if debugging LLSEC or RX/TX internals, these tracepoints alone are insufficient.
- Study notes: macros such as `LOCAL_ENTRY/ASSIGN` and `CCA_ENTRY/ASSIGN` keep per-event boilerplate low.

## `sources/bpf-next/net/mac802154/tx.c`
- Purpose: transmit path, synchronous fallback worker, MLME transmission helpers, and queue synchronization/holding semantics.
- Important symbols: `ieee802154_tx`, `ieee802154_subif_start_xmit`, `ieee802154_mlme_tx[_locked]`, `ieee802154_sync_queue`, `ieee802154_monitor_start_xmit`.
- Dependencies: CRC-CCITT, LLSEC encryptor, driver ops async/sync xmit, queue helpers in `util.c`.
- Integration role: normal data TX goes through LLSEC then device xmit; MLME commands/beacons use locked helper paths that stop/sync the queue.
- Risks: comment notes same header/security vs encrypted payload visibility issue as RX; queue-state assumptions are enforced with WARNs, so ordering bugs may become hard-to-debug stalls.
- Study notes: if hardware omits FCS support, software appends it; async driver path updates stats immediately, sync path does so in worker after success.

## `sources/bpf-next/net/mac802154/util.c`
- Purpose: queue stop/wake primitives, TX completion/error handling, and device stop helper.
- Important symbols: `ieee802154_hold_queue`, `ieee802154_release_queue`, `ieee802154_disable_queue`, `ieee802154_xmit_complete`, `ieee802154_xmit_error`, `ieee802154_stop_device`.
- Dependencies: RCU iteration over interfaces, netif queue APIs, hrtimer for IFS delays, driver stop op.
- Integration role: central queue discipline shared by data TX and MLME operations; completion callbacks from drivers land here.
- Risks: queue hold count (`hold_txs`) and ongoing TX accounting must stay balanced; otherwise interfaces can remain stopped indefinitely.
- Study notes: `ifs_handling` determines whether completion releases the queue immediately or after SIFS/LIFS timer expiry.

## `sources/bpf-next/net/mctp/Kconfig`
- Purpose: build-time feature switches for MCTP core, optional flow support, and KUnit tests.
- Important symbols: `MCTP`, `MCTP_TEST`, `MCTP_FLOWS`.
- Dependencies: `NET`; tests require `MCTP=y` and `KUNIT=y`; flows select `SKB_EXTENSIONS`.
- Integration role: gates compilation of core protocol and optional skb-extension-based flow tracking used in routing code/tests.
- Risks: `MCTP_TEST` only builds when MCTP is built-in, not module; `MCTP_FLOWS` is hidden and test-selected.
- Study notes: flow support is optional in code via `#ifdef CONFIG_MCTP_FLOWS`.

## `sources/bpf-next/net/mctp/Makefile`
- Purpose: object composition for MCTP core and tests.
- Important symbols: `mctp-objs := af_mctp.o device.o route.o neigh.o`; `obj-$(CONFIG_MCTP_TEST) += test/utils.o`.
- Dependencies: `CONFIG_MCTP`, `CONFIG_MCTP_TEST`.
- Integration role: indicates the core is a single linked `mctp.o`, while KUnit test sources are included from `af_mctp.c`/`route.c` and share common helpers from `test/utils.o`.
- Risks: tests are partly included via C inclusion rather than separate objects, so static internals remain testable but coupling is high.
- Study notes: `device.o`, `route.o`, `neigh.o`, `af_mctp.o` form the visible runtime core.

## `sources/bpf-next/net/mctp/af_mctp.c`
- Purpose: AF_MCTP datagram socket implementation, bind/connect/sendmsg/recvmsg, tag ioctls, socket lifecycle, and module init/exit.
- Important symbols: `mctp_bind`, `mctp_connect`, `mctp_sendmsg`, `mctp_recvmsg`, `mctp_ioctl_{alloctag,droptag}`, `mctp_sk_hash/unhash`, `mctp_pf_create`.
- Dependencies: route/device/neigh subsystems, socket core, tag/key logic from `route.c`, tracepoints from `<trace/events/mctp.h>`.
- Integration role: user API entrypoint for MCTP; converts sockaddr parameters into route lookups or direct-addressing destinations, and receives reassembled payloads from route input.
- Risks: bind/connect semantics are strict and subtle around `MCTP_NET_ANY`; tag allocation unwind paths depend on lock ordering correctness; direct addressing is opt-in via `MCTP_OPT_ADDR_EXT`.
- Study notes: first payload byte is socket-exposed `smctp_type`; recv reconstructs `sockaddr_mctp` from skb control block and MCTP header rather than from a sideband route object.

## `sources/bpf-next/net/mctp/device.c`
- Purpose: MCTP device registration/lifetime plus RTNL address management and AF_MCTP link attributes.
- Important symbols: `__mctp_dev_get`, `mctp_dev_put`, `mctp_rtm_{new,del}addr`, `mctp_register_netdev`, notifier-driven `mctp_register/mctp_unregister`.
- Dependencies: netdevice notifier chain, rtnetlink AF hooks, route/neigh helpers for local address and device cleanup.
- Integration role: attaches `struct mctp_dev` to eligible netdevices, manages per-device EID lists, and exposes netlink address notifications.
- Risks: address array replacement uses manual allocation/swap plus spinlock; readers must honor RCU/refcount contracts; only certain device types auto-register (`ARPHRD_MCTP`, loopback, none).
- Study notes: local EID addition also creates a local route via `mctp_route_add_local`; AF-specific link attrs expose `IFLA_MCTP_NET` and physical binding.

## `sources/bpf-next/net/mctp/neigh.c`
- Purpose: neighbour table for mapping MCTP EIDs to link-layer addresses, with rtnetlink add/delete/dump support.
- Important symbols: `mctp_neigh_add/remove/lookup`, `mctp_neigh_remove_dev`, RTM handlers for NEIGH operations.
- Dependencies: per-net namespace state (`net->mctp.neighbours`), `mctp_dev` refs, RCU list traversal, rtnetlink parsing.
- Integration role: outbound route output consults this table to resolve next-hop EIDs into hardware addresses.
- Risks: teardown path in `mctp_neigh_net_exit` schedules RCU frees without explicit list deletion in this visible code, so correctness depends on namespace lifetime assumptions; no dynamic discovery logic is present here.
- Study notes: only static neighbours are supported in these handlers; lookup returns `-EHOSTUNREACH` when missing.

## `sources/bpf-next/net/mctp/route.c`
- Purpose: MCTP routing, tag/key management, fragmentation/reassembly, packet receive hook, route netlink API, and optional flow tracking.
- Important symbols: `mctp_route_lookup`, `mctp_local_output`, `mctp_dst_input/output`, `mctp_alloc_local_tag`, `mctp_lookup_key`, `mctp_do_fragment_route`, `mctp_route_add/remove`.
- Dependencies: packet type hook on `ETH_P_MCTP`, per-net route/bind/key tables, neighbour lookup, device refs, skb extensions when `CONFIG_MCTP_FLOWS`.
- Integration role: the protocol core: outbound sendmsg uses dst lookup + fragmentation; inbound packets are routed to local delivery or onward output, with reassembly and socket matching by bind or key.
- Risks: heavy concurrency around `keys_lock` plus per-key lock; reassembly state and manual/preallocated tag semantics are complex; route lookup allows gateway chains up to depth 32 and silently fails beyond that.
- Study notes: bind matching widens from exact `(dest,src)` to network-only/ANY; tag ownership uses inverse on-wire semantics (`MCTP_HDR_FLAG_TO` vs userspace `MCTP_TAG_OWNER`); source EID is taken from the first local address on the chosen device.

## `sources/bpf-next/net/mctp/test/route-test.c`
- Purpose: KUnit coverage for fragmentation, input routing, reassembly, key matching, multi-network behavior, flow metadata, gateway routing, neighbour-based output, and bind precedence.
- Important symbols: large parameterized suites around `mctp_do_fragment_route`, `mctp_dst_input`, `mctp_local_output`, bind lookup cases, gateway MTU cases.
- Dependencies: test helpers from `utils.h`, direct inclusion into `route.c`, optional `CONFIG_MCTP_FLOWS`.
- Integration role: exercises internal static functions and protocol invariants that are otherwise hard to test externally.
- Risks: tests rely on intimate knowledge of internal queues/lists/refcounts; if internals change, many tests become brittle. One desc helper prints `msgsize`/`mtu` reversed in the string, which is cosmetic but misleading.
- Study notes: especially valuable for understanding tag/key matching rules, fragment sequencing, loop detection, and network-ID separation.

## `sources/bpf-next/net/mctp/test/sock-test.c`
- Purpose: KUnit coverage for socket-layer behavior, especially extended addressing and bind conflict rules.
- Important symbols: `mctp_test_sock_sendmsg_extaddr`, `mctp_test_sock_recvmsg_extaddr`, parameterized bind-conflict tests, `mctp_test_bind_invalid`.
- Dependencies: static stub redirection for `mctp_local_output`, helpers from `utils.h`, kernel socket helpers.
- Integration role: validates AF_MCTP user API semantics separately from deeper routing/reassembly tests.
- Risks: tests assume default net is `1`; failures in shared helper cleanup could contaminate later bind-conflict assertions.
- Study notes: extended-address tests show how `addr_ext` switches sendmsg/recvmsg to use `sockaddr_mctp_ext` and `mctp_skb_cb` link-layer metadata.

## `sources/bpf-next/net/mctp/test/utils.c`
- Purpose: mock MCTP netdevice/route/socket test scaffolding.
- Important symbols: `mctp_test_create_dev*`, `mctp_test_create_route_{direct,gw}`, `mctp_test_dst_setup`, skb constructors, `mctp_test_bind_run`.
- Dependencies: netdevice registration, core MCTP device attachment, direct manipulation of `net->mctp.routes`.
- Integration role: reusable infrastructure for route/socket KUnit suites; simulates TX by queueing skbs.
- Risks: helpers bypass some production APIs by writing route lists directly and mutating `mdev->addrs`; good for unit tests, not representative of all runtime invariants.
- Study notes: test routes default to `RTN_UNSPEC` and custom output; `mctp_test_dst_setup` infers source EID from first configured device address.

## `sources/bpf-next/net/mctp/test/utils.h`
- Purpose: declarations and small test-only structs shared by MCTP KUnit suites.
- Important symbols: `struct mctp_test_dev`, `struct mctp_test_route`, `struct mctp_test_bind_setup`, helper prototypes, `MCTP_DEV_TEST_MTU`.
- Dependencies: MCTP core headers and KUnit.
- Integration role: common ABI for route/socket tests.
- Risks: mirrors internal assumptions about `struct mctp_route` and `struct mctp_dev`; upstream internal changes can ripple here.
- Study notes: `mctp_test_bind_setup` encodes both bind and optional connect peer, which directly maps to the AF_MCTP bind/connect interaction rules under test.

## `sources/bpf-next/net/mpls/Kconfig`
- Purpose: MPLS build configuration for core support, routing, GSO helper, and IP-over-MPLS tunnels.
- Important symbols: `MPLS`, `NET_MPLS_GSO`, `MPLS_ROUTING`, `MPLS_IPTUNNEL`.
- Dependencies: routing needs `NET_IP_TUNNEL` and `PROC_SYSCTL`; IP tunnel support depends on `LWTUNNEL` and `MPLS_ROUTING`.
- Integration role: determines which MPLS implementation units are built in this tree subset.
- Risks: no code shown here, but config dependencies imply some features are only meaningful with specific tunnel/sysctl infrastructure enabled.
- Study notes: top-level `MPLS` defaults off.

## `sources/bpf-next/net/mpls/Makefile`
- Purpose: MPLS object composition.
- Important symbols: `obj-$(CONFIG_NET_MPLS_GSO) += mpls_gso.o`, `obj-$(CONFIG_MPLS_ROUTING) += mpls_router.o`, `mpls_router-y := af_mpls.o`, `obj-$(CONFIG_MPLS_IPTUNNEL) += mpls_iptunnel.o`.
- Dependencies: corresponding Kconfig symbols.
- Integration role: shows `af_mpls.o` is the visible routing core object grouped into `mpls_router.o`.
- Risks: none in isolation.
- Study notes: this subset only exposes build wiring, not MPLS implementation bodies.
