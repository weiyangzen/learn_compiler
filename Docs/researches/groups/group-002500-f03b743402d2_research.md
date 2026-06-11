## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fw_update.c`
- Purpose: devlink-driven PLDM firmware update path for ICE NIC flash components. It matches PLDM records to the device, sends package/component metadata to firmware, erases and writes inactive NVM banks, activates the new banks, and reports required reset behavior.
- Important symbols: `struct ice_fwu_priv` carries the `pldmfw` context plus PF/extack state and activation/reset bookkeeping. Core flow is `ice_devlink_flash_update()` -> `pldmfw_flash_image()` with driver callbacks in `ice_fwu_ops_e810`/`ice_fwu_ops_e822`.
- Component handling: only `NVM_COMP_ID_OROM`, `NVM_COMP_ID_NVM`, and `NVM_COMP_ID_NETLIST` are accepted. These map to devlink component names `fw.undi`, `fw.mgmt`, and `fw.netlist`, to specific flash modules, and to activation flags.
- Firmware/AdminQ dependencies: heavy use of NVM AQ helpers such as `ice_nvm_set_pkg_data`, `ice_nvm_pass_component_tbl`, `ice_aq_update_nvm`, `ice_aq_erase_nvm`, `ice_nvm_write_activate`, plus event wait helpers `ice_aq_prep_for_event`/`ice_aq_wait_for_event`. It also depends on the generic Linux `pldmfw` parser/executor.
- Integration role: this is the ICE implementation behind devlink flash update. It also exposes `ice_get_pending_updates()` and `ice_write_one_nvm_block()` for related driver flows.
- Risks: correctness depends on firmware event ordering and long waits (`15 * HZ` write completion, `300s` erase timeout). Several paths translate firmware status into generic `-EIO`, so root-cause detail is mostly in logs/extack. Component filtering for `params->component` only supports `fw.mgmt`; other single-component requests are rejected.
- Study notes: `ice_check_component_response()` is the policy gate for whether firmware allows a component update. `ice_op_pci_match_record()` is a special E822 matcher that treats zero TLV values as wildcards and also accepts `ICE_DEV_ID_E822_SI_DFLT`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fw_update.h`
- Purpose: public declarations for the firmware update entry points used elsewhere in the driver.
- Important symbols: `ice_devlink_flash_update()`, `ice_get_pending_updates()`, `ice_write_one_nvm_block()`.
- Dependencies: relies on `struct devlink`, `struct devlink_flash_update_params`, `struct netlink_ext_ack`, and the ICE PF type from other headers.
- Integration role: thin interface layer exposing the devlink flash handler, pending-update query, and a reusable single-block flash write primitive.
- Risks/study notes: no local types or guards beyond the include guard; behavior is entirely defined in `ice_fw_update.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_gnss.c`
- Purpose: GNSS support for E810T-class hardware, exposing the onboard u-blox receiver through the Linux GNSS subsystem and servicing it over AdminQ I2C operations.
- Important symbols: `ice_gnss_do_write()` handles the device-specific write chunking rule, `ice_gnss_read()` is the delayed worker that polls/read-drains GNSS bytes, and `ice_gnss_init()`/`ice_gnss_exit()` own lifecycle. User-facing GNSS ops are in `ice_gnss_ops`.
- Device protocol details: reads the big-endian length register at `ICE_GNSS_UBX_DATA_LEN_H`, caps reads to `PAGE_SIZE`, uses repeated-start for length fetches, and writes around the “cannot write a single byte” hardware limitation by splitting into 5-byte logical UBX transactions implemented as 4-byte I2C payloads plus address byte.
- Dependencies: Linux GNSS core (`gnss_allocate_device`, `gnss_register_device`, `gnss_insert_raw`), kthread worker APIs, and ICE AQ I2C helpers `ice_aq_read_i2c`/`ice_aq_write_i2c`. Presence detection uses `ice_read_pca9575_reg()` and time-sync/netlist capabilities.
- Integration role: optional ancillary feature on top of the NIC driver; `pf->gnss_serial` owns the worker context and `pf->gnss_dev` is the registered GNSS device.
- Risks: polling is perpetual while open because `ice_gnss_read()` always requeues itself; bad hardware responses only downgrade to debug/error logs. Read buffering is page-sized even if the device advertises more data. Open/write paths reject if GNSS flag/state is not fully initialized.
- Study notes: `ice_gnss_is_module_present()` is the hardware gate; it requires source timer ownership, GPS presence in netlist, and a PCA9575 presence pin indicating the module is installed.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_gnss.h`
- Purpose: GNSS constants, local worker state, and config-dependent function declarations.
- Important symbols: bus/protocol constants such as `ICE_E810T_GNSS_I2C_BUS`, `ICE_GNSS_UBX_I2C_BUS_ADDR`, write/read sizing macros, and `struct gnss_serial` holding the PF back-pointer plus delayed worker.
- Configuration: feature is compiled behind `CONFIG_GNSS`; otherwise inline stubs make calls no-ops and module presence always false.
- Integration role: shared contract for GNSS code and the rest of the driver.
- Risks/study notes: timing behavior is encoded here (`20 ms` poll delay, `100 ms` post-message delay), so tuning or regressions will usually start from this header.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_hw_autogen.h`
- Purpose: machine-generated MMIO register and bitfield definitions for ICE hardware blocks.
- Important symbols: thousands of address macros covering AdminQ/mailbox rings, interrupts, reset/status, scheduler/queue state, flow director, timestamping/PTP, NVM, GPIO, power, and statistics. Some helpers branch by MAC type, e.g. `GL_MDET_TX_TCLAN_BY_MAC(hw)`.
- Dependencies: relies on common bit helpers like `BIT`, `GENMASK`, and ICE mask helpers such as `ICE_M`.
- Integration role: low-level ABI surface between driver code and the device register layout. Other ICE source files depend on these macros instead of hardcoding offsets.
- Risks: because it is generated, local manual edits are likely wrong or temporary. Any mismatch between this file and the actual hardware/firmware spec would propagate widely. There is no type safety; call sites must choose correct register family and MAC-specific variant.
- Study notes: useful to scan by subsystem prefix (`PF_FW_*`, `GLINT_*`, `GLNVM_*`, `GLTSYN_*`, etc.). The `*_BY_MAC(hw)` macros mark places where E800/E830 layouts diverge.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_hwmon.c`
- Purpose: exposes internal device temperature telemetry through Linux hwmon/sysfs.
- Important symbols: `ice_hwmon_read()` maps hwmon temperature attributes to fields from `struct ice_aqc_get_sensor_reading_resp`; `ice_hwmon_is_visible()` marks them read-only; `ice_hwmon_init()`/`ice_hwmon_exit()` register and unregister the hwmon device.
- Configuration/data mapping: only one `temp` channel is exported, with `input`, `max`, `crit`, and `emergency`. `TEMP_FROM_REG()` converts firmware register units to millidegrees Celsius by multiplying by 1000.
- Dependencies: hwmon core, `ice_aq_get_sensor_reading()`, and sensor capability bits from `pf->hw.dev_caps.supported_sensors`.
- Integration role: optional operational telemetry feature attached to the PF device; only PF0 exports temperature.
- Risks: no caching, so every sysfs read performs an AQ sensor query. Unsupported types/attrs return `-EOPNOTSUPP`. Feature silently stays absent on older firmware or non-primary PFs.
- Study notes: `ice_is_internal_reading_supported()` is the eligibility check; it combines PF index filtering with capability bit `ICE_SENSOR_SUPPORT_E810_INT_TEMP_BIT`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_hwmon.h`
- Purpose: small config-gated interface for hwmon lifecycle hooks.
- Important symbols: `ice_hwmon_init()` and `ice_hwmon_exit()`.
- Configuration: gated by `CONFIG_ICE_HWMON`; stubbed out otherwise.
- Integration role: lets broader PF init/teardown paths call hwmon hooks without scattered `#ifdef`s.
- Risks/study notes: this file is purely interface glue; all semantics are in `ice_hwmon.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_idc.c`
- Purpose: inter-driver communication layer for the RDMA auxiliary device model. It creates/tears down the auxiliary device, brokers events to the RDMA driver, and exposes exported helpers for queue sets, filters, resets, and MSI-X vectors.
- Important symbols: `ice_send_event_to_aux()` safely calls the auxiliary driver's `event_handler` under `adev_mutex` and `device_lock`. `ice_init_rdma()` allocates `pf->cdev_info` plus `iidc_priv`, assigns an `aux_idx` via `ice_aux_id`, and marks ROCEv2 support. `ice_rdma_finalize_setup()` fills VSI/QoS-dependent data and plugs the aux device.
- Exported API: `ice_add_rdma_qset()`, `ice_del_rdma_qset()`, `ice_rdma_request_reset()`, `ice_rdma_update_vsi_filter()`, `ice_alloc_rdma_qvector()`, `ice_free_rdma_qvector()` are all `EXPORT_SYMBOL_GPL`, so they are intended for the RDMA side to call back into the netdev driver.
- Dependencies: auxiliary bus framework, IIDC RDMA structs from Intel kernel headers, IRQ allocator in `ice_irq.c`, and core scheduling/VSI/filter/reset helpers from the ICE driver.
- Integration role: bridge between the Ethernet PF and an external RDMA auxiliary driver instance named `"roce"` or `"iwarp"`.
- Risks: state spans multiple subsystems and locks; misordered teardown could race with aux driver callbacks. The code assumes RDMA enablement gates most operations. `ice_unplug_aux_dev()` assumes `pf->cdev_info` is still valid while deleting the aux device.
- Study notes: `ice_plug_aux_dev()` is where auxiliary device identity is formed (`adev->id = pf->aux_idx`, name from `rdma_protocol`). `ice_adev_release()` frees the container allocated for the aux device.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_idc_int.h`
- Purpose: internal IDC header exposing only the event-send helper and the Intel IIDC RDMA includes needed by ICE code.
- Important symbols: `ice_send_event_to_aux(struct ice_pf *, struct iidc_rdma_event *)`.
- Dependencies: `<linux/net/intel/iidc_rdma.h>` and `<linux/net/intel/iidc_rdma_ice.h>`.
- Integration role: minimal internal declaration boundary to avoid leaking all of `ice_idc.c`.
- Risks/study notes: tiny header; useful mainly to locate the event path into the aux driver.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_irq.c`
- Purpose: interrupt resource management for PF MSI-X vectors plus a separate virtual IRQ bitmap for SR-IOV VF-facing allocation.
- Important symbols: tracker initialization via `ice_init_irq_tracker()` and `ice_init_virt_irq_tracker()`, allocation/free via `ice_alloc_irq()` and `ice_free_irq()`, and VF-space allocation via `ice_virt_get_irqs()`/`ice_virt_free_irqs()`.
- Allocation model: static vectors come from `pci_alloc_irq_vectors()`. If the platform supports dynamic MSI-X growth, additional vectors are represented as `dynamic` entries and materialized via `pci_msix_alloc_irq_at()`. XArray allocation guarantees lowest available index.
- Dependencies: PCI/MSI-X core, xarray, bitmap helpers, and PF capability fields such as `num_msix_vectors`. `ice_get_default_msix_amount()` folds in RSS, FDIR, and RDMA needs.
- Integration role: central IRQ allocator used by the main netdev path and by RDMA via the exported wrappers in `ice_idc.c`.
- Risks: the division between static and dynamic entries is subtle; callers must honor the returned `msi_map.index < 0` failure contract. VF “virtual” IRQ indices are just PF-relative bookkeeping for programming registers, not full allocations.
- Study notes: `pf->msix.rest` feeds the virtual tracker base/range, so SR-IOV IRQ assignment is explicitly the tail of the PF-allowed vector space.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_irq.h`
- Purpose: data structures and prototypes for IRQ tracking/allocation.
- Important symbols: `struct ice_irq_entry`, `struct ice_irq_tracker`, `struct ice_virt_irq_tracker`, and the public prototypes for PF and VF IRQ allocation helpers.
- Integration role: shared declaration layer for interrupt setup and per-feature vector consumers.
- Risks/study notes: comments clarify that `ice_virt_irq_tracker.base` is the first PF MSI-X vector reserved for VF use, which matters when interpreting PF-relative interrupt registers.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lag.c`
- Purpose: large SR-IOV-aware link aggregation implementation. It tracks bonding state from netdev notifiers, manages switch resources and recipes, moves VF scheduling nodes and queues between ports during failover/reset, and coordinates switchdev/eswitch/RDMA side effects.
- Important symbols: `struct ice_lag` state is manipulated through notifier-driven flows such as `ice_lag_changeupper_event()`, `ice_lag_info_event()`, and `ice_lag_process_event()`. Initialization is `ice_init_lag()`, teardown `ice_deinit_lag()`, reset rebuild `ice_lag_rebuild()`.
- Feature gating: `ice_lag_init_feature_support_flag()` enables `ICE_F_ROCE_LAG`, `ICE_F_SRIOV_LAG`, and `ICE_F_SRIOV_AA_LAG` based on firmware caps plus package support for lport extraction (`ice_pkg_has_lport_extract()`).
- Hardware/programming role: installs custom switch recipes and rules (`ice_create_lag_recipe()`, `ice_lag_cfg_fltr()`, `ice_lag_cfg_lp_fltr()`), manipulates SWIDs (`ice_lag_primary_swid()`, `ice_lag_set_swid()`), adjusts prune lists, and issues scheduler/queue move commands such as `ice_aq_cfg_lan_txq()` and `ice_aq_move_sched_elems()`.
- Bond modes: supports active-backup and active-active. Active-backup tracks a single `active_port`; active-active maintains `port_bitmap`, placeholder secondary VSIs in `sec_vf[]`, and per-VF queue homes in `q_home[][]`.
- Dependencies: extensive reliance on ICE scheduler/VSI/QoS/switchdev helpers, netdevice bonding notifier APIs, workqueues, and eswitch representor state. Many operations are tied to `pf->lag_mutex`.
- Integration role: this is the coordination layer allowing VF/SR-IOV behavior to remain functional and steer traffic correctly while PF netdevices are bonded.
- Risks: very stateful and cross-device; correctness depends on notifier order, matching DCB configs, switchdev state, and resource symmetry between two PFs. Queue/node migration has many partial-failure points and often logs warnings rather than rolling back. Several paths assume exactly two ICE members in the bond.
- Study notes: start with `ice_lag_process_event()` to see event dispatch, then `ice_lag_chk_comp()` for eligibility rules, then either `ice_lag_monitor_act_bkup()` or `ice_lag_monitor_act_act()` for runtime movement logic. Reset-specific helpers are `ice_lag_prepare_vf_reset()`, `ice_lag_complete_vf_reset()`, and `ice_lag_rebuild()`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lag.h`
- Purpose: LAG state definitions, constants, and public helper declarations.
- Important symbols: role enum `ice_lag_role`, port/index/bitmap constants, retry/config constants, `struct ice_lag`, `struct ice_lag_netdev_list`, and `struct ice_lag_work`.
- Data model: `struct ice_lag` holds bond topology, active/primary flags, active-active bookkeeping (`q_home`, `sec_vf`, `port_bitmap`), switch recipe IDs, and installed rule IDs.
- Integration role: shared interface for init/rebuild/reset/failover helpers used elsewhere in the driver.
- Risks/study notes: `struct ice_lag` is dense and encodes both policy state and hardware resource IDs; it is the map for understanding `ice_lag.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lan_tx_rx.h`
- Purpose: low-level transmit/receive descriptor formats, queue context layouts, and related bit definitions for the ICE LAN datapath.
- Important symbols: RX descriptors (`union ice_32byte_rx_desc`, `union ice_32b_rx_flex_desc`, `struct ice_32b_rx_flex_desc_nic`, `..._nic_2`), TX descriptors (`struct ice_tx_desc`, `struct ice_tx_ctx_desc`), filter programming descriptor `struct ice_fltr_desc`, queue contexts `struct ice_rlan_ctx`, `struct ice_tlan_ctx`, and `struct ice_txtime_ctx`.
- ABI role: this header is effectively the software view of the NIC descriptor ABI. Bit masks such as `ICE_TXD_QW1_CMD_M`, status/error enums, RxDID values, and context field shifts are consumed by fast-path code and control-plane queue setup.
- Dependencies: standard endianness types plus common ICE constants/macros. Many values are hardware-defined field positions and sizes.
- Integration role: central shared header for datapath setup and packet completion parsing; other modules will program rings and decode descriptors using these exact layouts.
- Risks: descriptor/layout drift would be catastrophic. The file mixes legacy and flexible RX descriptor variants, so callers must select the right struct based on queue configuration. Field units differ by context (`bytes`, `dwords`, `128-byte units`), making misuse easy.
- Study notes: useful anchors are `enum ice_rxdid` for flex profile selection, `enum ice_tx_desc_cmd_bits` for transmit command encoding, and the `ice_rlan_ctx`/`ice_tlan_ctx` structs for queue bring-up semantics.
