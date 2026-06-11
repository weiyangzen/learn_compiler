## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/macsec_fs.c`
- Purpose: implements mlx5 MACsec flow steering for TX, RX, and optional RoCE traffic, including flow-table lifecycle, SA rule install/remove, fs_id bookkeeping, and packet reformat/metadata actions.
- Key symbols: `struct mlx5_macsec_fs`, `mlx5_macsec_tx/rx`, `mlx5_macsec_tables`, `mlx5_fs_id`; entry points are `mlx5_macsec_fs_init/cleanup`, `mlx5_macsec_fs_add_rule/del_rule`, `mlx5_macsec_add_roce_rule`, `mlx5_macsec_del_roce_rule`, stats helpers.
- Configuration/details: hard-coded table levels/group sizes (`TX_*`, `RX_*`, `RDMA_*`), sectag constants, `RX_NUM_OF_RULES_PER_SA == 2`, `MLX5_MACSEC_NUM_OF_SUPPORTED_INTERFACES` usage via `ida_alloc_range`, TX SCI->fs_id hash and RX fs_id->state hash.
- Dependencies/integration: depends heavily on mlx5 flow steering APIs (`mlx5_create_flow_table`, groups, rules, counters, modify headers, reformat objects), Linux MACsec types (`struct macsec_context`, `macsec_secy`), RoCE namespaces, notifier chain `mdev->macsec_nh`, and xarray/rhashtable/refcount infrastructure.
- Risks: complex multi-stage cleanup paths; refcounted FT lifetime must match per-rule lifetime; RX/TX `macsec_devices_list` is initialized only in TX init here, so call ordering matters; RX no-SCI rule is conditioned on SCI port bits matching `MACSEC_PORT_ES`; RoCE paths add cross-domain metadata dependencies that are easy to break if register usage changes.
- Study notes: follow the flow as `*_init` -> `*_ft_get/create` -> `*_add_rule` -> notifier -> `*_del_rule`; note how RX writes fs_id into `metadata_reg_b/c_5` and TX matches on `metadata_reg_a`; this file is the steering/control-plane side, not crypto object creation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/macsec_fs.h`
- Purpose: public/internal interface for the MACsec steering module.
- Key symbols: metadata encoding helpers (`MLX5_MACSEC_METADATA_MARKER`, `MLX5_MACSEC_RX_METADAT_HANDLE`, `mlx5_macsec_fs_set_tx_fs_id`, `MLX5_MACSEC_TX_METADATA`), limits (`MLX5_MACEC_RX_FS_ID_MAX`, `MLX5_MACSEC_NUM_OF_SUPPORTED_INTERFACES`), `struct mlx5_macsec_rule_attrs`, `struct mlx5_macsec_stats`, `enum mlx5_macsec_action`.
- Dependencies/integration: gated by `CONFIG_MLX5_MACSEC`; consumers call `mlx5_macsec_fs_init`, `mlx5_macsec_fs_add_rule`, `mlx5_macsec_fs_del_rule`, and stats helpers.
- Risks: metadata layout is ABI-like between steering rules and later packet consumers; typo-like macro name `MLX5_MACEC_RX_FS_ID_MAX` is visible API and cannot be casually renamed.
- Study notes: this header documents the key metadata contract for MACsec RX/TX matching more than the operational behavior.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/mlx5.h`
- Purpose: small shared lib header for core helpers not belonging in the public driver header.
- Key symbols: reserved GID management prototypes, CR dump helpers, `mlx5_uplink_netdev_get/put`, `mlx5_get_sd`, `mlx5_set_sd`.
- Dependencies/integration: touches `mdev->mlx5e_res` and `dev->sd`; used by subsystems that need synchronized uplink netdev access or Socket-Direct state access.
- Risks: `mlx5_uplink_netdev_get()` unconditionally `netdev_hold(netdev, ...)`; callers rely on `uplink_netdev` being valid when invoked.
- Study notes: this is a glue header; actual behavior lives elsewhere.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/mpfs.c`
- Purpose: manages the hardware MPFS L2 table, mapping MAC addresses to HW entries with software refcounting.
- Key symbols: `struct mlx5_mpfs`, `struct l2table_node`, `mlx5_mpfs_init/cleanup`, `mlx5_mpfs_add_mac`, `mlx5_mpfs_del_mac`, `mlx5_mpfs_enable/disable`, low-level `set_l2table_entry_cmd`/`del_l2table_entry_cmd`.
- Dependencies/integration: uses `MLX5_CMD_OP_SET_L2_TABLE_ENTRY` / `DELETE_L2_TABLE_ENTRY`, eswitch-manager capability checks, bitmap allocation, `lib/mpfs.h` hash helpers.
- Risks: enable path may partially program hardware before an error and leaves already-installed entries active; cleanup warns if hash still populated; disable ignores command failures when deleting entries.
- Study notes: behavior is “software hash + hardware table slot bitmap”; when disabled, MACs remain tracked in software and are pushed later by `mlx5_mpfs_enable()`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/mpfs.h`
- Purpose: internal definitions and helpers for MPFS MAC-hash bookkeeping.
- Key symbols: `struct l2addr_node`, hash sizing macros, `mlx5_mpfs_foreach`, `l2addr_hash_find/add/del`, config-gated init/cleanup/enable/disable declarations.
- Dependencies/integration: relies on `ether_addr_equal`, `ether_addr_copy`, hlist APIs, and `kzalloc_obj`.
- Risks: macros embed allocation and deletion behavior, so callers must understand ownership; hash key is only `addr[5]`, so collisions are expected and resolved by list traversal.
- Study notes: useful for understanding how MPFS software state stores MACs independent of HW slot assignment.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/nv_param.c`
- Purpose: exposes selected non-volatile device configuration items through devlink params by reading/writing the `MNVDA` register format.
- Key symbols: many register layout structs (`mlx5_ifc_*_bits`), helpers `mlx5_nv_param_read/write`, devlink param handlers for `ENABLE_SRIOV`, `TOTAL_VFS`, `cqe_compress_type`, `swp_l4_csum_mode`, and register helpers like `mlx5_nv_param_read_sw_offload_conf`.
- Dependencies/integration: depends on `mlx5_core_access_reg`, `devlink` param framework, `MLX5_REG_MNVDA`, and PF-only registration via `mlx5_nv_param_register_dl_params`.
- Configuration/details: supports access modes `NEXT/CURRENT/DEFAULT`; string enums are hard-coded (`balanced/aggressive`, `default/full_csum/l4_only`); SR-IOV handling distinguishes global vs per-PF NVRAM controls.
- Risks: code mutates shared `mnvda` buffers and sometimes reuses `data` pointers across `memset()`/re-read boundaries; correctness depends on `MLX5_ADDR_OF` recalculation discipline. `TOTAL_VFS` validate uses `val.vu16` while set/get use `vu32`, which is worth checking. Writes are permanent devlink params, so mistakes are persistent.
- Study notes: the main pattern is read current NV blob, patch a field in `configuration_item_data`, then write the whole blob back; capability reads gate user-visible validation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/nv_param.h`
- Purpose: declaration header for NV-param devlink registration.
- Key symbols: `mlx5_nv_param_register_dl_params`, `mlx5_nv_param_unregister_dl_params`.
- Dependencies/integration: includes `devlink.h` and mlx5 driver headers; used by higher-level devlink setup.
- Risks: none in the header itself.
- Study notes: intentionally minimal; all semantics live in `nv_param.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/pci_vsc.c`
- Purpose: provides access to PCI vendor-specific capability (VSC) gateway registers, including gateway locking, space selection, register/block reads, writes, and semaphore-space operations.
- Key symbols: bitfield macros (`MLX5_EXTRACT`, `MLX5_MERGE`), `mlx5_pci_vsc_init`, `mlx5_vsc_gw_lock/unlock`, `mlx5_vsc_gw_set_space`, `mlx5_vsc_gw_read_block_fast`, `mlx5_vsc_sem_set_space`.
- Dependencies/integration: uses PCI config-space accessors, `dev->vsc_addr`, `pci_cfg_access_lock`, and VSC register layout offsets encoded locally.
- Risks: callers must obey lock/unlock protocol; fast block read trusts monotonic `next_read_addr` and returns short progress count on failure; repeated polling uses sleep-based backoff and can still return `-EBUSY`.
- Study notes: this is low-level firmware/debug plumbing; “space” is a selected VSC subaddress domain, not PCI BAR space.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/pci_vsc.h`
- Purpose: public internal interface for VSC helpers.
- Key symbols: `enum mlx5_vsc_state`, `MLX5_VSC_SPACE_SCAN_CRSPACE`, declarations for gateway ops, `mlx5_vsc_accessible()`.
- Dependencies/integration: `mlx5_vsc_accessible()` is just `!!dev->vsc_addr`.
- Risks: accessible only means a vendor capability offset was found, not that every operation will succeed.
- Study notes: consumers should guard VSC operations with `mlx5_vsc_accessible()` and gateway lock discipline.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/port_tun.c`
- Purpose: manages port-level tunnel entropy-calculation settings for encapsulation reformat users, especially coordinating VXLAN-like enable cases and NVGRE disable cases.
- Key symbols: `struct mlx5_port_tun_entropy_flags`, `mlx5_init_port_tun_entropy`, `mlx5_tun_entropy_refcount_inc/dec`, internal setters/query helpers.
- Dependencies/integration: depends on `mlx5_query_ports_check` / `mlx5_set_ports_check` and reformat type constants such as `MLX5_REFORMAT_TYPE_L2_TO_VXLAN` and `MLX5_REFORMAT_TYPE_L2_TO_NVGRE`.
- Risks: global/port-scoped entropy settings are shared mutable firmware state; the refcount logic forbids disabling entropy for GRE if enabling entries exist, so callers must handle `-EOPNOTSUPP`; decrement only treats VXLAN and NVGRE explicitly, not `L2_TO_L3_TUNNEL`.
- Study notes: the module is a policy layer over firmware capabilities, not packet processing itself.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/port_tun.h`
- Purpose: data structure and API for tunnel entropy reference management.
- Key symbols: `struct mlx5_tun_entropy` with counters, enabled flag, and mutex; `mlx5_init_port_tun_entropy`, `mlx5_tun_entropy_refcount_inc/dec`.
- Dependencies/integration: used by encapsulation/reformat code that needs coordinated entropy toggling.
- Risks: callers must pair inc/dec correctly by reformat type or counters drift.
- Study notes: the structure tracks aggregate policy, not per-rule objects.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/sd.c`
- Purpose: implements Socket-Direct “combined netdev” support across multiple PFs/host buses, electing a primary device and steering traffic between primary and secondary devices using cross-VHCA flow-table aliasing.
- Key symbols: `struct mlx5_sd`, `mlx5_sd_init/cleanup`, channel-index helpers, `mlx5_sd_get_adev/put_adev`, and private setup stages `sd_init`, `sd_register`, `sd_cmd_set_primary/secondary`.
- Dependencies/integration: requires devcom group coordination, debugfs, `mlx5_cmd_allow_other_vhca_access`, alias-object create/destroy commands, flow steering namespaces, NIC vport SD-group query, and `mlx5_fs_cmd_*` helpers.
- Configuration/details: `MLX5_SD_MAX_GROUP_SZ` is 2, so code currently supports primary + one secondary; group id combines native port num and SD group.
- Risks: multi-device state machine is fragile; cleanup must unwind partially configured secondaries and debugfs; lock ordering between devcom and auxiliary-device locks is explicitly documented and critical; feature silently skips if capability checks fail.
- Study notes: this is one of the strongest integration points in the subset: it ties PCI topology, firmware capabilities, flow steering, device-com grouping, and auxiliary-device exposure together.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/sd.h`
- Purpose: public internal interface for Socket-Direct helpers and peer iteration macros.
- Key symbols: channel mapping helpers, `mlx5_sd_get_adev/put_adev`, init/cleanup, and `mlx5_sd_for_each_*` macros.
- Dependencies/integration: depends on `struct auxiliary_device` and `mlx5_sd_primary_get_peer`.
- Risks: iteration macros assume `mlx5_sd_primary_get_peer()` semantics and `MLX5_SD_MAX_GROUP_SZ` limit; callers must handle `NULL` returns.
- Study notes: useful for spotting how other code traverses SD peers without knowing storage details.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/sf.h`
- Purpose: tiny helper header for subfunction capability queries.
- Key symbols: `mlx5_sf_start_function_id`, config-gated `mlx5_sf_supported`, `mlx5_sf_max_functions`.
- Dependencies/integration: wraps capability fields `sf_base_id`, `sf`, `max_num_sf`, `log_max_sf`.
- Risks: none beyond capability interpretation.
- Study notes: header-only capability helpers; behavior differs under `CONFIG_MLX5_SF`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/smfs.c`
- Purpose: thin wrappers around software-managed flow steering (`mlx5dr`) objects to bridge classic flow-spec structures into direct rule APIs.
- Key symbols: `mlx5_smfs_matcher_create/destroy`, `mlx5_smfs_table_get_from_fs_ft`, `mlx5_smfs_action_create_dest_table`, `mlx5_smfs_action_create_flow_counter`, `mlx5_smfs_rule_create/destroy`.
- Dependencies/integration: depends entirely on `mlx5dr`/DR headers and uses `struct mlx5_flow_spec` match buffers as matcher masks and rule values.
- Risks: no extra validation; callers must provide properly initialized `mlx5_flow_spec` and action arrays.
- Study notes: this file is adapter glue, not policy.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/smfs.h`
- Purpose: declaration header for the SMFS wrapper layer.
- Key symbols: matcher/table/action/rule wrapper prototypes.
- Dependencies/integration: includes software steering headers directly.
- Risks: exposes direct dependence on DR types to users of this wrapper.
- Study notes: keep in mind this is not a stable public API; it mirrors `mlx5dr` closely.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/st.c`
- Purpose: manages PCIe TPH steering-tag state and software index allocation for devices that support memory-key PCIe TPH.
- Key symbols: `struct mlx5_st`, `struct mlx5_st_idx_data`, `mlx5_st_create/destroy`, `mlx5_st_alloc_index`, `mlx5_st_dealloc_index`.
- Dependencies/integration: uses PCIe TPH APIs (`pcie_enable_tph`, `pcie_tph_get_cpu_st`, `pcie_tph_set_st_entry`), xarray allocation, `CONFIG_MLX5_SF` parent sharing for SFs, and `dev->st`.
- Configuration/details: supports “direct mode” when no ST table exists; otherwise reserves entry 0 for “no steering tag”.
- Risks: `mlx5_st_dealloc_index()` erases xarray entry but does not `kfree(idx_data)`, so visible code suggests a memory leak unless some external mechanism reclaims it; sharing parent `st` for SFs means lifetime is tied to parent device.
- Study notes: important ABI detail is whether consumers get a raw tag (`direct_mode`) or a table index (`indirect mode`); callers must treat returned `st_index` abstractly.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/tout.c`
- Purpose: stores driver timeout defaults, then optionally overrides them from firmware init-segment and DTOR register values.
- Key symbols: `struct mlx5_timeouts`, default table `tout_def_sw_val`, `mlx5_tout_init/cleanup`, `mlx5_tout_query_iseg`, `mlx5_tout_query_dtor`, `_mlx5_tout_ms`.
- Dependencies/integration: uses BAR-mapped init segment (`dev->iseg`), `MLX5_REG_DTOR`, `mlx5_core_access_reg`, and helper macros to decode timeout fields.
- Risks: FW-reported values silently override software defaults only when nonzero; timeout arithmetic adds dependent values in some cases (`fw_reset` includes PCI toggle, `pci_sync_update` includes teardown).
- Study notes: this file explains where `mlx5_tout_ms(dev, ...)` values in `main.c` come from.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/tout.h`
- Purpose: timeout enum and public accessors/macros.
- Key symbols: `enum mlx5_timeouts_types`, init/query/cleanup prototypes, `mlx5_tout_ms(dev, type)` macro.
- Dependencies/integration: `mlx5_tout_ms` token-pastes names like `FW_INIT` to enum members like `MLX5_TO_FW_INIT_MS`.
- Risks: macro use requires the symbolic suffix without `_MS`; misuse is compile-time, not runtime.
- Study notes: distinguishes pre-init, init-segment, and DTOR-derived timeout classes.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/vxlan.c`
- Purpose: tracks configured VXLAN UDP destination ports in hardware and software.
- Key symbols: `struct mlx5_vxlan`, `struct mlx5_vxlan_port`, `mlx5_vxlan_create/destroy`, `mlx5_vxlan_add_port`, `mlx5_vxlan_del_port`, `mlx5_vxlan_lookup_port`, `mlx5_vxlan_reset_to_default`.
- Dependencies/integration: uses mlx5 FW commands `ADD_VXLAN_UDP_DPORT` / `DELETE_VXLAN_UDP_DPORT`, PF and `tunnel_stateless_vxlan` capability gating, RCU hash table for port lookup.
- Risks: `mlx5_vxlan_add_port()` does not check for duplicates before programming hardware and inserting into the hash; duplicate callers may produce duplicate software entries or FW command failure depending on firmware behavior. `lookup_port()` returns `NULL` in a `bool` function when not allowed, which is harmless but sloppy.
- Study notes: default IANA port `4789` is always added on create and preserved by reset-to-default.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/vxlan.h`
- Purpose: API and capability helpers for VXLAN port management.
- Key symbols: `mlx5_vxlan_max_udp_ports`, `mlx5_vxlan_allowed`, config-gated create/destroy/add/del/lookup/reset prototypes.
- Dependencies/integration: uses `CONFIG_VXLAN` and `MLX5_CAP_ETH(max_vxlan_udp_ports)`.
- Risks: “allowed” means the pointer is not `ERR_PTR`/`NULL`; callers must still respect hardware max-port limits externally.
- Study notes: error-pointer contract from `mlx5_vxlan_create()` is central.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/main.c`
- Purpose: main mlx5 core PCI driver lifecycle: probe/remove, firmware/HCA bring-up, capability querying and setting, load/unload, error recovery, and orchestration of many subsystems.
- Key symbols: `mlx5_init_one`, `mlx5_uninit_one`, `mlx5_load_one`, `mlx5_unload_one`, `mlx5_mdev_init/uninit`, `probe_one`, `remove_one`, `mlx5_core_driver`; important helpers include `wait_fw_init`, `set_hca_cap`, `mlx5_function_enable/open/setup`, `mlx5_init_once`, `mlx5_load`.
- Dependencies/integration: central nexus for PCI, devlink, command interface, health, page allocator, EQ/IRQ, flow steering, eswitch, SR-IOV, FPGA, clock, VXLAN/Geneve, MACsec-capable pieces indirectly, Socket-Direct-related state, notifier init, and many compile-time features.
- Configuration/details: module params `debug_mask` and `prof_sel`; capability setting logic selectively mutates HCA caps (ODP, atomics, RoCE, port selection, general_2, etc.); `types[]` drives HCA-cap allocation; recovery path distinguishes full vs light probe.
- Risks: extremely deep init/unwind chains; correctness depends on preserving teardown ordering. Some helper paths intentionally continue on non-fatal optional-feature failures. `mlx5_try_fast_unload()` changes behavior under panic/shutdown and can skip full software cleanup. Capability-setting logic mixes current caps, max caps, devlink params, and firmware writeability, which is easy to regress.
- Study notes: read this as layered phases: `mdev_init` allocates software state, `pci_init` maps hardware, `function_setup` makes FW/HCA usable, `init_once` allocates long-lived subsystems, `load` starts runtime services, then device registration happens. Error handlers reverse roughly that order.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/mcg.c`
- Purpose: minimal wrappers to attach/detach QPs from multicast groups.
- Key symbols: `mlx5_core_attach_mcg`, `mlx5_core_detach_mcg`.
- Dependencies/integration: uses `attach_to_mcg` / `detach_from_mcg` FW commands and RDMA `union ib_gid`.
- Risks: no local validation beyond command formatting; callers own QPN/GID correctness.
- Study notes: simple command marshaling file.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/mlx5_core.h`
- Purpose: central internal header for mlx5 core, exposing logging macros, common structs, core prototypes, capability helpers, and many subsystem interfaces.
- Key symbols: logging macros (`mlx5_core_dbg/err/warn/info`), VHCA access structs, `mlx5_flexible_inlen`, core lifecycle prototypes, feature helpers (`mlx5_core_is_sf`, `mlx5_pcie_cong_event_supported`, `mlx5_sriov_is_enabled`, many port and command prototypes).
- Dependencies/integration: this is the internal dependency hub for the entire subset; many files include it for `struct mlx5_core_dev` access and subsystem APIs.
- Risks: header breadth increases coupling; macro-heavy API means silent semantic dependencies, especially around caps and logging. `mlx5_flexible_inlen()` is one of the few explicit overflow defenses.
- Study notes: use this header to map where fields on `struct mlx5_core_dev` are consumed indirectly, but actual struct definition is elsewhere.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/mlx5_irq.h`
- Purpose: declarations for IRQ table management and vector request/release helpers.
- Key symbols: table init/create/destroy APIs, `mlx5_ctrl_irq_request/release`, vector request helpers, affinity helpers, `MLX5_COMP_EQS_PER_SF`.
- Dependencies/integration: used by main driver bring-up and SF-related IRQ allocation; config-gated affinity helpers degrade to `-EOPNOTSUPP` or plain release behavior without `CONFIG_MLX5_SF`.
- Risks: header only; caller expectations differ by config.
- Study notes: good map of IRQ services the rest of core can consume.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/mr.c`
- Purpose: command wrappers for memory-region-related objects: mkeys, PSVs, and special terminate-scatter-list mkey query.
- Key symbols: `mlx5_core_create_mkey`, `mlx5_core_destroy_mkey`, `mlx5_core_query_mkey`, `mlx5_core_create_psv`, `mlx5_core_destroy_psv`, `mlx5_core_get_terminate_scatter_list_mkey`.
- Dependencies/integration: uses FW commands for mkeys/PSVs and helpers like `mlx5_idx_to_mkey`, `mlx5_mkey_to_idx`; exports symbols for RDMA consumers.
- Risks: `create_mkey` depends on caller-prepared input buffer contents, including low 8 bits of key; no extra sanity checks beyond FW return. `mlx5_core_get_terminate_scatter_list_mkey()` falls back silently to `MLX5_TERMINATE_SCATTER_LIST_LKEY` when unsupported or query fails.
- Study notes: this file is a pure command-marshaling layer; actual MR policy and lifetime live in higher RDMA code.
