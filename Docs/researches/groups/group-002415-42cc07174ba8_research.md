## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_sriov.c`
- Purpose: SR-IOV control plane for the `bnxt` PF/VF path. It implements VF ndo operations, VF resource reservation/freeing through HWRM, VF request forwarding/validation, VF representor interaction, and VF-side MAC synchronization.
- Important symbols: `bnxt_set_vf_mac()`, `bnxt_set_vf_vlan()`, `bnxt_set_vf_bw()`, `bnxt_set_vf_spoofchk()`, `bnxt_set_vf_trust()`, `bnxt_set_vf_link_state()`, `bnxt_get_vf_config()`, `bnxt_sriov_configure()`, `bnxt_cfg_hw_sriov()`, `bnxt_hwrm_exec_fwd_req()`, `bnxt_approve_mac()`, `bnxt_update_vf_mac()`.
- Configuration gates: almost all real logic is under `#ifdef CONFIG_BNXT_SRIOV`; the `#else` side provides stubs so callers can compile without SR-IOV support. Some behavior is also firmware-version/capability gated via `bp->hwrm_spec_code` and `bp->fw_cap`.
- Dependencies: Linux SR-IOV and netdevice ndo APIs, PCI SR-IOV helpers, HWRM request helpers from `bnxt_hwrm.h`, representor hooks from `bnxt_vfr.h`, and firmware ABI structs from `linux/bnxt/hsi.h`.
- Integration role: PF enable/disable flows allocate per-VF DMA request buffers, reserve firmware resources, optionally create switchdev VF representors, and later reclaim PF resources. On the VF side, `bnxt_update_vf_mac()` and `bnxt_approve_mac()` coordinate PF-approved admin MAC handling.
- Risks: cleanup paths are intricate and stateful (`active_vfs`, `hw_resc` consumption, DMA pages, representors); forwarded VF request validation is selective and many HWRM request types fall through unchanged; `bnxt_is_trusted_vf()` refreshes trust state via HWRM without checking the refresh result before reading cached flags.
- Study notes: the file mixes three concerns that are worth tracing separately: PF VF lifecycle, PF mediation of forwarded VF HWRM commands, and VF self-management. `bnxt_hwrm_func_vf_resc_cfg()` is the main resource-accounting routine.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_sriov.h`
- Purpose: public SR-IOV interface for the driver and compile-time guard macros for forwarded-response sizing.
- Important symbols: `BNXT_FWD_RESP_SIZE_ERR`, `BNXT_EXEC_FWD_RESP_SIZE_ERR`, `BNXT_REJ_FWD_RESP_SIZE_ERR`, `BNXT_VF_MIN_RSS_CTX`, `BNXT_VF_MAX_RSS_CTX`, `BNXT_VF_MIN_L2_CTX`, `BNXT_VF_MAX_L2_CTX`, plus prototypes for VF ndo handlers and SR-IOV lifecycle helpers.
- Dependencies: relies on HWRM request struct layouts from the firmware ABI headers because the size macros use `offsetof()` into HWRM input structs.
- Integration role: ties `bnxt_sriov.c` into the rest of the driver and centralizes the request-size safety checks used before copying encapsulated VF/PF messages.
- Risks: these macros are ABI-sensitive; if HWRM struct layouts change, the bounds logic must stay aligned with firmware definitions.
- Study notes: the header is thin but important because the size macros explain why forwarded request/response helpers in `bnxt_sriov.c` reject oversized messages before memcpy.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_tc.c`
- Purpose: TC flower offload implementation for BNXT, including flow parsing, hardware capability filtering, HWRM flow/tunnel programming, shared-L2/tunnel handle deduplication, and periodic hardware stats collection.
- Important symbols: `bnxt_tc_setup_flower()`, `bnxt_init_tc()`, `bnxt_shutdown_tc()`, `bnxt_tc_flow_stats_work()`, `bnxt_tc_parse_flow()`, `bnxt_tc_parse_actions()`, `bnxt_hwrm_cfa_flow_alloc()`, `bnxt_hwrm_cfa_flow_free()`, tunnel helpers such as `bnxt_tc_get_encap_handle()` / `bnxt_tc_get_decap_handle()`.
- Dependencies: flower classifier APIs, `flow_dissector`, TC action types, VXLAN/tunnel APIs, route/neighbour lookup for encap/decap header resolution, HWRM CFA commands from the firmware ABI, and VF representor helpers from `bnxt_vfr.h`.
- Integration role: converts kernel TC rules into BNXT firmware flow objects. It supports PF-origin and VF-representor-origin flows by setting `src_fid`, and it shares tunnel/L2 programming across multiple rules via rhashtable-backed caches.
- Hardware/config limits visible here: requires `bp->hwrm_spec_code >= 0x10803`; only chain 0 is accepted; tunnel encap only supports IPv4/VXLAN; partial wildcarding is rejected for MACs, VLAN TPID, and ethertype; L4 port matches require TCP/UDP.
- Risks: many software-side validations intentionally reject rules that Linux TC can express; tunnel resolution depends on current routing/neighbour state and only accepts egress through the PF or PF-backed VLAN device; flow replacement deletes old hardware state before the new allocation is guaranteed to succeed.
- Study notes: understand this file in layers: parse rule/actions into `struct bnxt_tc_flow`, run `bnxt_tc_can_offload()`, allocate shared tunnel/L2 references, then issue `HWRM_CFA_FLOW_ALLOC`. The stats path is a separate batch polling mechanism with wraparound handling.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_tc.h`
- Purpose: type definitions and public entry points for BNXT flower offload.
- Important symbols: `struct bnxt_tc_l2_key`, `bnxt_tc_l3_key`, `bnxt_tc_l4_key`, `bnxt_tc_actions`, `bnxt_tc_flow`, `bnxt_tc_tunnel_node`, `bnxt_tc_l2_node`, `bnxt_tc_flow_node`; action and flow flag bitfields; `bnxt_tc_flower_enabled()` inline.
- Configuration gates: real definitions exist only under `CONFIG_BNXT_FLOWER_OFFLOAD`; otherwise the header exports no-op or `-EOPNOTSUPP` stubs.
- Dependencies: uses core networking types such as `struct ip_tunnel_key`, flow offload command types, and driver-owned `bnxt_tc_flow_stats`.
- Integration role: establishes the in-memory schema that `bnxt_tc.c` uses for rule parsing, HWRM programming, and cache bookkeeping. The fixed `BNXT_TC_L2_KEY_LEN` is especially relevant to the shared-L2 rhashtable keys.
- Risks: the `bnxt_eth_addr_key_mask_invalid` macro depends on local helper functions like `is_wildcard()` existing in the `.c` compilation unit; the compact L2 key length means only the first 16 bytes of the struct participate in hash keying.
- Study notes: the header makes clear that offload caching is split across three domains: flow cookie table, shared L2 table, and shared tunnel tables.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ulp.c`
- Purpose: auxiliary-device and ULP integration layer, mainly for RDMA and `fwctl`. It manages auxiliary device lifetime, exported registration hooks, MSI-X/stat-context sharing, message passthrough to firmware, and suspend/resume style stop/start handling.
- Important symbols: `bnxt_register_dev()`, `bnxt_unregister_dev()`, `bnxt_send_msg()`, `bnxt_ulp_stop()`, `bnxt_ulp_start()`, `bnxt_ulp_irq_stop()`, `bnxt_ulp_irq_restart()`, `bnxt_ulp_async_events()`, `bnxt_register_async_events()`, `bnxt_aux_devices_init()/add()/del()/uninit()`, `bnxt_auxdev_id_alloc()/free()`.
- Dependencies: Linux auxiliary bus, IDA, netdevice locking, HWRM helpers, and external ULP-facing types from `linux/bnxt/ulp.h`.
- Integration role: exposes BNXT resources to upper-layer protocol drivers through `struct bnxt_en_dev` and `struct bnxt_ulp`, including MSI-X vector descriptions, doorbell geometry, BAR pointer, flags, and asynchronous firmware event delivery.
- Concurrency/state handling: uses `bp->auxdev_lock`, per-`edev` `en_dev_lock`, RCU for `ulp_ops`, and memory barriers around async event bitmap publication/consumption.
- Risks: auxiliary device lifecycle is multi-stage and errors partially disable capabilities, especially RDMA (`BNXT_FLAG_ROCE_CAP` may be cleared on init/add failures); stop/start paths special-case `FWCTL`, so callers need to understand that not all auxdevs are suspended identically.
- Study notes: the file is mostly infrastructure rather than data path. The exported interface surface is the key: ULPs register ops/handles, request MSI-X/stat resources, receive async events, and send raw HWRM messages through `bnxt_send_msg()`.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_vfr.c`
- Purpose: VF representor implementation for switchdev SR-IOV mode, including HWRM VFR allocation/free, representor netdevice setup, representor TX/RX path glue, TC hookup, and devlink eswitch mode switching.
- Important symbols: `bnxt_vf_reps_create()`, `bnxt_vf_reps_destroy()`, `bnxt_vf_reps_alloc()`, `bnxt_vf_reps_free()`, `bnxt_vf_reps_open()`, `bnxt_vf_reps_close()`, `bnxt_get_vf_rep()`, `bnxt_vf_rep_rx()`, `bnxt_dl_eswitch_mode_get()`, `bnxt_dl_eswitch_mode_set()`, `bnxt_dev_is_vf_rep()`.
- Dependencies: compiled only with `CONFIG_BNXT_SRIOV`; depends on HWRM CFA VFR commands, devlink eswitch APIs, TC flower support from `bnxt_tc.h`, metadata dst muxing, and the PF’s VF state (`bp->pf.vf[...]`).
- Integration role: when the PF is in `DEVLINK_ESWITCH_MODE_SWITCHDEV`, each VF gets a representor netdevice backed by firmware CFA actions/codes. RX packets are mapped back from CFA code to representor netdev, while TX packets are muxed back to the PF lower device through `metadata_dst`.
- Risks: representor lifecycle is tightly coupled to PF open/close and firmware reset handling; `cfa_code_map` is published/unpublished manually to protect RX-path lookups; error paths must unwind both firmware VFR objects and registered netdevices.
- Study notes: there are two allocation planes to trace: kernel netdevices and firmware VFR handles. `bnxt_vf_reps_create()` does both for steady state, while `bnxt_vf_reps_alloc()/free()` only manipulate firmware resources during hot reset.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_vfr.h`
- Purpose: representor-facing declarations and SR-IOV-conditional helpers.
- Important symbols: `MAX_CFA_CODE`, representor lifecycle prototypes, `bnxt_vf_rep_get_fid()` inline, `bnxt_dev_is_vf_rep()`, and devlink eswitch mode accessors.
- Configuration gates: real interfaces appear only under `CONFIG_BNXT_SRIOV`; otherwise consumers get stubs returning inert values.
- Dependencies: depends on the internal `struct bnxt_vf_rep` layout being visible through other headers because `bnxt_vf_rep_get_fid()` dereferences `netdev_priv(dev)`.
- Integration role: links SR-IOV/TC code to representor-specific functionality without forcing all callers to know representor internals.
- Risks: the inline `bnxt_vf_rep_get_fid()` assumes `dev` really is a BNXT VF representor; callers should use `bnxt_dev_is_vf_rep()` first.
- Study notes: small header, but it defines the cross-file seam between SR-IOV control, representor RX steering, and TC offload source-FID selection.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_xdp.c`
- Purpose: XDP fast path for BNXT, covering RX-side XDP execution, XDP_TX/XDP_REDIRECT transmit descriptor setup, XDP program attach/detach, RX-hash export, and XDP-aware skb construction.
- Important symbols: `bnxt_xmit_bd()`, `bnxt_tx_int_xdp()`, `bnxt_rx_xdp()`, `bnxt_xdp_xmit()`, `bnxt_xdp()`, `bnxt_xdp_set()`, `bnxt_xdp_buff_init()`, `bnxt_xdp_buff_frags_free()`, `bnxt_xdp_build_skb()`, `bnxt_xdp_rx_hash()`.
- Dependencies: Linux XDP/BPF core APIs, page-pool helpers, BNXT ring/doorbell abstractions, DMA mapping APIs, and completion metadata formats from `linux/bnxt/hsi.h`.
- Integration role: reuses BNXT TX/RX rings for XDP operations. RX runs the BPF program, can recycle/reuse page-backed buffers, and can redirect or bounce packets back through the TX ring. TX completion recycles redirect frames or RX pages accordingly.
- Configuration/behavior constraints: XDP setup is rejected if MTU exceeds `BNXT_MAX_PAGE_MODE_MTU` without frag-capable XDP, if HDS is enabled, or if RX/TX rings are not combined (`BNXT_FLAG_SHARED_RINGS`). Enabling XDP changes ring counts and requires NIC reopen if the device is running.
- Risks: ring producer/consumer handling is subtle and interleaves RX and TX ownership; `bnxt_rx_xdp()` conditionally suppresses RX producer updates based on TX availability; XDP frags require careful page recycling on every action path.
- Study notes: the critical path is `bnxt_rx_xdp()`: run program, decide action, handle buffer ownership, and schedule TX doorbells/events. `bnxt_xmit_bd()` is the low-level descriptor writer shared by XDP_TX and redirect transmit.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_xdp.h`
- Purpose: public XDP declarations and the BNXT-private `xdp_md` wrapper used for RSS hash export.
- Important symbols: `DECLARE_STATIC_KEY_FALSE(bnxt_xdp_locking_key)`, `struct bnxt_xdp_buff`, and prototypes for XDP TX/RX helpers, program setup, skb build helper, and RSS hash extraction.
- Dependencies: ties together generic XDP types with BNXT completion records (`struct rx_cmp`, `struct rx_cmp_ext`).
- Integration role: allows other BNXT compilation units to invoke XDP attach/RX/TX helpers and exposes the driver-specific context layout that `bnxt_xdp_rx_hash()` expects.
- Risks: `struct bnxt_xdp_buff` is cast from `xdp_md`-style context in `bnxt_xdp_rx_hash()`, so callers must pass the exact BNXT wrapper, not a generic `xdp_buff`.
- Study notes: this header is small, but it documents the cross-file contract that BNXT uses to attach completion metadata to XDP processing.
