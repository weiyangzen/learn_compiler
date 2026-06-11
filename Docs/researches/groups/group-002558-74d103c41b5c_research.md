## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xdp.h`
- Purpose: shared XDP/AF_XDP transmit-side declarations and hot-path helpers for mlx5e; defines how XDP frames are tracked, queued, inlined, and doorbelled.
- Important symbols: `enum mlx5e_xdp_xmit_mode` distinguishes completion cleanup paths (`FRAME`, `PAGE`, `XSK`); `union mlx5e_xdp_info` is the FIFO payload for completion bookkeeping; inline thresholds are set by `MLX5E_XDP_MIN_INLINE`, `MLX5E_XDP_INLINE_WQE_MAX_DS_CNT`, and `MLX5E_XDP_INLINE_WQE_SZ_THRSD`.
- Dispatch/config: `INDIRECT_CALLABLE_DECLARE(...)` exposes two transmit/check implementations, likely normal vs MPWQE, with `mlx5e_set_xmit_fp()` selecting them; `mlx5e_xdp_tx_enable/disable()` toggle `MLX5E_STATE_XDP_TX_ENABLED` and `MLX5E_STATE_XDP_ACTIVE`.
- Dependencies: Linux XDP/XSK APIs, mlx5 queue types from `en.h` and `en/txrx.h`, DMA/page metadata, and device notify path `mlx5e_notify_hw()`.
- Integration role: central contract used by normal XDP, AF_XDP TX, and completion polling code; helpers like `mlx5e_xdp_mpwqe_add_dseg()` and FIFO push/pop are small but critical building blocks used by `.c` datapath files.
- Risks/study notes: several helpers rely on queue invariants and exact layout assumptions; `mlx5e_xdp_mpwqe_add_dseg()` mixes inline copy and DMA segments based on runtime load; `mlx5e_xdp_get_inline_state()` uses fixed watermarks, so behavior under heavy backlog is policy encoded in the header, not runtime-configured.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/pool.c`
- Purpose: lifecycle management for AF_XDP buffer pools bound to mlx5e channels, including DMA mapping, pool registration, and open/close of XSK RX/TX objects.
- Important symbols: `mlx5e_xsk_enable_locked()` is the main attach path; `mlx5e_xsk_disable_locked()` is the symmetric detach path; `mlx5e_build_xsk_param()` extracts `headroom`, `chunk_size`, and `unaligned`.
- Dependencies: `xsk_pool_dma_map/unmap`, `mlx5e_open_xsk()/close_xsk()`, `mlx5e_build_xsk_channel_param()`, `mlx5e_validate_xsk_param()`, NAPI/queue state bits, and channel reopen/update helpers.
- Integration role: this is the `.ndo_bpf` pool-setup backend exposed via `mlx5e_xsk_setup_pool()`. It bridges userspace AF_XDP pool binding into mlx5e channel state and hardware objects.
- Risks: enable/disable is stateful and lock-protected by `state_lock`; reference counting of `xsk->pools` is manual; some validation is deferred until open/XDP enable paths, but `validate_closed:` tries to catch invalid configs earlier.
- Study notes: there is explicit performance warning logic for oversize striding RQ UMR mode; closed-device and no-XDP-program cases intentionally only stage configuration instead of opening queues immediately.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/pool.h`
- Purpose: small public header for XSK pool access/setup helpers.
- Important symbols: `mlx5e_xsk_get_pool()` safely returns the per-channel `xsk_buff_pool *`; prototypes for `mlx5e_build_xsk_param()` and `mlx5e_xsk_setup_pool()`.
- Dependencies: `struct mlx5e_params`, `struct mlx5e_xsk`, and netdevice/XSK types from `en.h`.
- Integration role: shared interface between AF_XDP setup code and queue/channel code that needs to inspect bound pools.
- Risks/study notes: `mlx5e_xsk_get_pool()` returns `NULL` for missing `xsk`, missing pool array, or out-of-range queue index; callers must treat `NULL` as “not configured,” not just error.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/rx.c`
- Purpose: AF_XDP RX datapath helpers for allocating UMEM-backed receive buffers and converting completed packets into either XDP-consumed frames or copied SKBs.
- Important symbols: `mlx5e_xsk_alloc_rx_mpwqe()` fills MPWQE UMR mappings for multiple XSK frames; `mlx5e_xsk_alloc_rx_wqes_batched()` and `mlx5e_xsk_alloc_rx_wqes()` populate cyclic RQ WQEs; `mlx5e_xsk_skb_from_cqe_*()` drive XDP-vs-SKB receive handling.
- Dependencies: XSK allocator APIs, mlx5 UMR WQEs/KSM/KLM/MTT formats, `mlx5e_xdp_handle()`, CQE parsing, DMA sync helpers, and `napi_alloc_skb()`.
- Integration role: this is the RX-side glue between AF_XDP UMEM memory and mlx5 receive queues for both striding MPWQE and regular linear/cyclic RQ modes.
- Risks: code relies on strict layout assumptions (`mlx5e_xdp_buff` aliasing `xdp_buff_xsk`, `log_num_frags == 0`, offsets expected to be zero); partial batch allocation fallback paths are subtle; skip-release bits/bitmaps must align with later completion/free code.
- Study notes: `XDP_PASS` always copies from UMEM into a fresh SKB here; zero-copy is used only for XDP actions, not for pass-to-stack delivery.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/rx.h`
- Purpose: RX-side AF_XDP function declarations.
- Important symbols: prototypes for MPWQE/cyclic allocation and SKB construction-from-CQE entry points.
- Dependencies: `en.h` for queue and CQE types.
- Integration role: narrow header consumed by queue setup and receive datapath code.
- Risks/study notes: no policy here; the interesting assumptions live in `rx.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/setup.c`
- Purpose: validates AF_XDP queue parameters and opens/closes dedicated XSK receive/transmit queue objects on a channel.
- Important symbols: `mlx5e_validate_xsk_param()` enforces chunk-size and queue-mode constraints; `mlx5e_open_xsk()` creates RX CQ, XSK RQ, TX CQ, and dedicated XSK XDPSQ; `mlx5e_activate_xsk()/deactivate_xsk()` synchronize enable state with recovery/NAPI.
- Dependencies: channel param builders, CQ/RQ/XDPSQ open/close helpers, queue mode checks (`legacy` vs `striding RQ`), XDP RXQ registration, and health/recovery hooks.
- Integration role: the operational half of AF_XDP support after `pool.c` stages a pool; it instantiates actual hardware/software queues for a bound pool.
- Risks: validation depends on `rqo->xsk` already being attached; activation/deactivation must coordinate with ICOSQ recovery and NAPI to avoid reposting RX WQEs during teardown.
- Study notes: separate `xsksq` is a deliberate isolation design so a disabled/re-enabled pool cannot receive stale completions from an older pool binding.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/setup.h`
- Purpose: public setup interface for AF_XDP validation and queue lifecycle.
- Important symbols: prototypes for `mlx5e_validate_xsk_param()`, `mlx5e_open_xsk()`, `mlx5e_close_xsk()`, `mlx5e_activate_xsk()`, `mlx5e_deactivate_xsk()`.
- Dependencies: `en.h` and forward declarations for channel params/XSK params.
- Integration role: lets pool management and channel/open paths call into XSK-specific object setup without exposing implementation details.
- Risks/study notes: enable/disable sequencing is implemented in the `.c` file; callers need external locking.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/tx.c`
- Purpose: AF_XDP TX datapath and wakeup handling on the dedicated XSK XDP SQ.
- Important symbols: `mlx5e_xsk_wakeup()` schedules NAPI/async ICOSQ work when userspace wants TX progress; `mlx5e_xsk_tx()` consumes descriptors from `xsk_buff_pool`, maps them into mlx5 XDP TX, and records completion metadata; `mlx5e_xsk_tx_post_err()` injects NOP CQEs for ordered error completion.
- Dependencies: XSK TX descriptor APIs, indirect-call XDP TX backend from `en/xdp.h`, async ICOSQ/NAPI state bits, and optional XSK TX metadata completion support.
- Integration role: userspace AF_XDP send path; it is effectively the producer side feeding the XDP SQ from UMEM descriptors.
- Risks: completion order is preserved even on TX rejection by posting NOPs; metadata completion doubles FIFO bookkeeping; `xsk_tx_release()` only happens after flush/doorbell, so failure paths must still maintain descriptor accounting correctly.
- Study notes: the return expression `!(budget && work_done)` is subtle; it encodes whether the caller consumed full budget or hit a “need retry/stop” condition.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/tx.h`
- Purpose: AF_XDP TX-side declarations.
- Important symbols: `mlx5e_xsk_wakeup()` and `mlx5e_xsk_tx()`.
- Dependencies: `en.h`.
- Integration role: small shared interface for ndo-xsk-wakeup and TX polling code.
- Risks/study notes: behavior is entirely in `tx.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/en_accel.h`
- Purpose: umbrella header for mlx5e acceleration features on TX/RX, combining TLS, IPsec, PSP, MACsec, and GENEVE-specific tunnel checksum/swapoffload handling.
- Important symbols: `mlx5e_accel_tx_begin()/ids_len()/eseg()/finish()` wrap per-packet offload preparation and WQE finalization; `mlx5_geneve_tx_allowed()` and `mlx5e_tx_tunnel_accel()` encode GENEVE SWP programming; `mlx5e_accel_init_rx/tx()` and cleanup variants initialize feature subsystems.
- Dependencies: many accel submodules (`ipsec_rxtx.h`, `ktls*.h`, `psp*.h`, `macsec.h`), skb tunnel helpers, and compile-time `CONFIG_*` gates.
- Integration role: this header is the generic TX/RX offload orchestration layer used by core packet send/receive code.
- Risks: ordering matters because some handlers may emit WQEs or modify packet/WQE layout; compile-time feature matrices can change behavior drastically; tunnel SWP setup is conditional on protocol parsing succeeding.
- Study notes: `MLX5E_ACCEL_ESEG_LEN` defines which part of `eth_seg` is owned by acceleration logic, useful when tracking overlap with generic TX formatting.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/fs_tcp.c`
- Purpose: creates TCP flow-steering tables used by acceleration features, notably kTLS RX, to steer specific socket 4-tuples into dedicated TIRs.
- Important symbols: `mlx5e_accel_fs_add_sk()` installs per-socket IPv4/IPv6 TCP rules; `mlx5e_accel_fs_tcp_create()/destroy()` manage flow tables; helper builders set exact outer-header matches for IPv4/IPv6.
- Dependencies: mlx5 flow-table namespace APIs, TTC default destinations, socket address extraction (`inet_sk`, `inet6_sk`), and feature gating through `CONFIG_IPV6`.
- Integration role: shared infrastructure consumed by kTLS RX to bind sockets to hardware steering entries.
- Risks: only TCP is supported; address matching is exact, not prefix-based; table creation assumes device support for `outer_ip_version`; failure to retarget TTC defaults leaves acceleration disabled.
- Study notes: two groups per table: a large exact-match group for socket rules and a final default group that forwards back to the normal TTC destination.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/fs_tcp.h`
- Purpose: public API for the TCP accel flow-steering table.
- Important symbols: create/destroy, add/delete socket rule; stubbed inline no-op versions when `CONFIG_MLX5_EN_TLS` is disabled.
- Dependencies: `en/fs.h`, socket and flow handle types.
- Integration role: lets kTLS code call into socket-steering without depending on implementation details.
- Risks/study notes: disabled-config stubs return `-EOPNOTSUPP` or no-op, so callers must tolerate feature absence cleanly.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec.c`
- Purpose: top-level mlx5e IPsec integration with Linux XFRM: state/policy validation, SA/policy object creation/destruction, workqueue-driven updates, netevent handling, and netdevice feature exposure.
- Important symbols: `mlx5e_xfrm_add_state()/del/free_state()` and `mlx5e_xfrm_add_policy()/del/free_policy()` implement `xfrmdev_ops`; `mlx5e_ipsec_build_accel_xfrm_attrs()` translates `xfrm_state` into mlx5 hardware attrs; `mlx5e_xfrm_update_stats()` pulls per-SA counters back into XFRM stats.
- Dependencies: XFRM core, crypto AEAD/geniv internals, mlx5 eswitch/IPsec FS helpers, ASO/lifetime logic, netevent notifier, and workqueues/xarrays.
- Integration role: this is the main OS-facing IPsec control plane for mlx5e, mediating between XFRM objects and lower-level hardware flow/context creation.
- Risks: validation surface is large and capability-dependent; several paths manipulate eswitch global block counters and must unwind correctly; asynchronous work updates ESN/MAC/drop state after SA creation.
- Study notes: packet-offload tunnel mode depends on extra encap checks and may be blocked dynamically; acquire-flow temporary SAs are special-cased and skip most hardware setup.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec.h`
- Purpose: central type/ABI header for mlx5e IPsec offload state, attributes, counters, work items, and exported helpers.
- Important symbols: `struct mlx5_accel_esp_xfrm_attrs` is the core SA hardware description; `struct mlx5e_ipsec_sa_entry` and `struct mlx5e_ipsec_pol_entry` carry XFRM object state plus installed flow/context objects; `enum mlx5_ipsec_cap` is the capability bitmask.
- Dependencies: Linux XFRM, mlx5 device/capability headers, ASO/devcom infrastructure, `en.h`.
- Integration role: shared contract between control-plane code (`ipsec.c`), flow-steering (`ipsec_fs.c`), hardware object code (`ipsec_offload.c`), and datapath (`ipsec_rxtx.c`).
- Risks: many packed semantics are encoded in bitfields and metadata usage; object layout must stay synchronized across multiple source files; metadata handle size is limited to 24 bits.
- Study notes: header clearly separates HW stats, SW stats, SA rule objects, and FT ownership structures, which helps map control-plane versus datapath responsibilities.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_fs.c`
- Purpose: builds and manages mlx5 flow-steering pipelines for IPsec RX/TX SA rules and policy rules, including tunnel/transport packet reformat, metadata tagging, counters, miss handling, and RoCE/eswitch integration.
- Important symbols: `mlx5e_accel_ipsec_fs_add_rule()/del_rule()/modify()` install SA flows; `mlx5e_accel_ipsec_fs_add_pol()/del_pol()` install policy flows; `rx_create()/tx_create()` allocate the RX/TX FT topologies; helpers like `setup_modify_header()` and `setup_pkt_reformat()` translate XFRM attrs into hardware actions.
- Dependencies: mlx5 flow tables/groups/chains, eswitch helpers, RoCE IPsec bridge helpers, packet reformat and modify-header APIs, counters, metadata register conventions, and per-direction/per-type capability checks from `ipsec.h`.
- Integration role: this is the real hardware steering implementation beneath the XFRM-facing control plane. It decides how decrypted/encrypted traffic and policy decisions move through mlx5 namespaces.
- Risks: very high complexity and many coupled invariants: metadata register usage, refcounted FT lifetime, special switchdev/FDB paths, tunnel encap blocking, and staged create/destroy error unwinds. A visible bug risk is address-mask handling in `setup_fte_addr6()`, where source/destination mask copies appear swapped.
- Study notes: RX pipeline comment documents the packet-offload graph and is worth following closely; policy priority support switches the design from a single FT to chains-based tables; packet offload temporarily blocks TC offload to avoid steering conflicts.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_offload.c`
- Purpose: hardware-object layer for IPsec SA contexts and ASO-based event/query handling.
- Important symbols: `mlx5_ipsec_device_caps()` synthesizes driver-visible capability bits from mlx5 HCA features; `mlx5_ipsec_create_sa_ctx()/free_sa_ctx()` manage encryption key plus IPsec general object; `mlx5e_ipsec_aso_query()` issues ASO WQEs to read/modify runtime SA state.
- Dependencies: mlx5 command interface, DEK/encryption-key helpers, ASO engine, capability macros, event notifier path, and IPsec attr/state definitions from `ipsec.h`.
- Integration role: this file is the hardware backend used by higher-level IPsec control code to create contexts and react to ESN/lifetime events.
- Risks: object modification only supports certain bitmasks and queries first to discover support; ASO query/update requires holding `x->lock` and serializes through a global ASO lock; lifetime math is subtle and split between control-plane initialization and event-time adjustments.
- Study notes: packet offload uses ASO registers for replay/ESN/lifetime state; object-change EQ events are turned into workqueue tasks that query ASO and then possibly mutate SW/HW state.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_rxtx.c`
- Purpose: datapath helpers for IPsec TX/RX packet handling around the generic mlx5e send/receive path.
- Important symbols: `mlx5e_ipsec_handle_tx_skb()` validates offloaded skb state, trims software trailer for non-GSO, sets IV, and prepares per-packet TX state; `mlx5e_ipsec_tx_build_eseg()` programs WQE metadata/trailer flags; `mlx5e_ipsec_offload_handle_rx_skb()` converts CQE metadata back into an XFRM `sec_path`.
- Dependencies: XFRM offload metadata, ESP helpers, skb header helpers, mlx5 WQE eth-seg fields, and SA lookup via `ipsec->sadb`.
- Integration role: fast-path bridge between mlx5 completion/WQE metadata and Linux IPsec stack semantics.
- Risks: assumes exactly one security association in `sec_path`; failures drop skbs and increment SW stats; RX path must clear/reset secpath on lookup miss to avoid later invalid dereference.
- Study notes: TX SWP programming differs by transport, tunnel, and “tunnel over transport” cases; IV insertion writes directly into the ESP IV field in skb data.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_rxtx.h`
- Purpose: public datapath header for IPsec TX/RX offload helpers and metadata interpretation.
- Important symbols: metadata macros decode CQE FT metadata into marker/syndrome/object ID; `struct mlx5e_accel_tx_ipsec_state` carries trailer sizing and XFRM references for TX; inline helpers gate checksum/GSO behavior.
- Dependencies: XFRM, skb, mlx5 WQE and CQE types.
- Integration role: lets generic TX/RX code detect IPsec flows and invoke the proper accel helpers.
- Risks: metadata format is ABI-like within the driver and depends on register encoding matching flow-steering setup; feature-check helper disables checksum/GSO for software IPsec or unsupported inner protocols.
- Study notes: `mlx5e_ipsec_txwqe_build_eseg_csum()` is the key place where IPsec-specific checksum offload semantics are layered onto generic TX WQE preparation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_stats.c`
- Purpose: ethtool stats-group exposure for mlx5e IPsec hardware and software counters.
- Important symbols: static descriptor arrays for `mlx5e_ipsec_hw_stats` and `mlx5e_ipsec_sw_stats`; group ops `num_stats`, `fill_strs`, `fill_stats`; `MLX5E_DEFINE_STATS_GRP(...)`.
- Dependencies: `mlx5e_accel_ipsec_fs_read_stats()` for hardware counter refresh, atomic64-backed SW counters, and generic mlx5e ethtool stat macros.
- Integration role: user-visible observability for IPsec offload activity and failures.
- Risks/study notes: HW stats are read into `priv->ipsec->hw_stats` then emitted through the generic stat formatter; SW stats are atomic counters only.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls.c`
- Purpose: top-level mlx5e kTLS integration for netdevice/TLS offload registration, key creation/destruction, and RX feature enable/disable handling.
- Important symbols: `mlx5_ktls_create_key()/destroy_key()` wrap DEK pool usage; `mlx5e_ktls_build_netdev()` advertises `NETIF_F_HW_TLS_{TX,RX}` and `tlsdev_ops`; `mlx5e_ktls_set_feature_rx()` toggles RX accel flow steering and reopens channels on first enable.
- Dependencies: Linux TLS offload API, DEK crypto helpers, `fs_tcp` acceleration tables, and per-direction TX/RX kTLS helpers defined elsewhere.
- Integration role: control-plane entrypoint from the netdev/TLS stack into mlx5e TLS support.
- Risks: RX capability depends on both hardware support and enough SQ WQEBBs for internal control WQEs; feature toggling can reopen channels; only AES-GCM TLS 1.2 is accepted here.
- Study notes: RX uses a separate flow-steering TCP table created on feature enable; generic kTLS object allocation/cleanup is split across `ktls.c` and per-direction sources.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls.h`
- Purpose: common kTLS declarations, capability checks, TLS state structs, and exported helper APIs.
- Important symbols: `mlx5e_is_ktls_device()`, `mlx5e_ktls_type_check()`, and per-direction init/cleanup/additional helpers; `struct mlx5e_tls` owns SW stats, workqueue, DEK pool, TX pool, and debugfs.
- Dependencies: Linux TLS headers, mlx5 crypto capability headers, `en.h`, compile-time `CONFIG_MLX5_EN_TLS`.
- Integration role: shared ABI between top-level kTLS code and TX/RX-specific implementations.
- Risks/study notes: disabled-config stubs return `-EOPNOTSUPP` or no-op; capability checks are conservative and exclude kdump and some subdevice cases.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_rx.c`
- Purpose: mlx5e kTLS RX offload implementation, including socket-to-flow-rule installation, TIR creation, hardware parameter WQEs, and asynchronous resync handling.
- Important symbols: `mlx5e_ktls_add_rx()/del_rx()` manage per-socket RX offload context; `post_static_params()` and `post_progress_params()` emit ICOSQ WQEs; `mlx5e_ktls_handle_rx_skb()` interprets TLS CQE status; resync machinery centers on `mlx5e_ktls_rx_resync_ctx` and `mlx5e_ktls_handle_get_psv_completion()`.
- Dependencies: TLS offload core, DEK/TIR helpers, `fs_tcp` per-socket rules, ICOSQ control-WQE layout, workqueues, socket lookup helpers, and NAPI-triggered resync flow.
- Integration role: this is the operational RX datapath/control-plane implementation for hardware TLS receive offload.
- Risks: concurrency is dense: refcounted per-socket contexts, deletion flags, work cancellation, delayed free until GET_PSV completion, list ownership under multiple locks, and async resync request lifecycle. Queue-full cases intentionally skip or retry resync work.
- Study notes: resync has two paths: packet-driven request start on CQE resync indication, then driver-issued GET_PSV to read hardware progress and end/cancel the async resync request; rule installation is deferred until TLS static/progress params complete.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_stats.c`
- Purpose: exports mlx5e kTLS software counters through ethtool stats.
- Important symbols: `mlx5e_ktls_sw_stats_desc`, `mlx5e_ktls_get_count()`, `mlx5e_ktls_get_strings()`, `mlx5e_ktls_get_stats()`.
- Dependencies: `priv->tls->sw_stats`, generic mlx5e stat formatting helpers, ethtool string helpers.
- Integration role: observability layer for kTLS context creation/deletion and pool activity.
- Risks/study notes: stats are SW-only and atomic64-backed; nothing here refreshes hardware state.
