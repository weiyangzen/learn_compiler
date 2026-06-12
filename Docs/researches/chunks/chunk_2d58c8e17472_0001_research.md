# Chunk Research: chunk_2d58c8e17472_0001

Source path: `sources/linux/drivers/scsi/qla4xxx/ql4_os.c`
Line range: 1-8899

## Scope

This chunk covers the main operating-system integration for the QLogic qla4xxx iSCSI HBA driver from file start through most of `qla4xxx_probe_adapter()`. It includes module parameters, SCSI and iSCSI transport templates, CHAP flash table handling, host/interface/session/connection parameter plumbing, endpoint creation, passthrough task handling, DDB/session construction from firmware flash entries, timer and DPC recovery logic, adapter DMA/register memory setup, boot target sysfs export, flashnode sysfs operations, DDB list discovery/login, and PCI probe initialization.

The chunk ends after the successful and failure paths of `qla4xxx_probe_adapter()` and immediately before `qla4xxx_prevent_other_port_reinit()` at line 8906. PCI remove, SCSI error-handler bodies after probe, PCI AER recovery, module init/exit, and final driver registration are outside this chunk.

## APIs And Entry Points

Primary tables wired in this chunk:

- `qla4xxx_driver_template`: SCSI host template with queueing, timed-out handling, abort/device-reset/target-reset/host-reset callbacks, `sdev_init`, `change_queue_depth`, sysfs host groups, and host reset support.
- `qla4xxx_iscsi_transport`: iSCSI offload transport exposing session/connection lifecycle, endpoint connect/poll/disconnect, parameter getters/setters, bsg request dispatch, ping, CHAP operations, flashnode CRUD/login/logout, and host statistics.
- `qla4xxx_isp_ops`, `qla4_82xx_isp_ops`, and `qla4_83xx_isp_ops`: per-hardware operation vectors for register mapping, PCI config, interrupt control, firmware start/reset, IOCB queue/complete, shadow queue reads, sysinfo, mailbox routing, IDC locks, direct/indirect register access, and ROM lock recovery.

Important visible callbacks and helpers:

- Module parameters configure sysfs boot export, reset policy, extended logging, MSI/MSI-X mode, queue depth, queue-full tracking, session recovery timeout, and minidump capture/enablement.
- `qla4xxx_isp_check_reg()` detects register disconnect values across 40xx/8022/8032/8042 register layouts.
- `qla4xxx_send_ping()` sends IPv4 or IPv6 ping IOCBs, trying IPv6 link-local first for iface 0/1 and then global IPv6 address slots.
- `qla4_attr_is_visible()` defines the sysfs-visible host, session, network, iface, and flashnode parameter sets for the iSCSI transport.
- CHAP helpers include `qla4xxx_create_chap_list()`, `qla4xxx_get_chap_by_index()`, `qla4xxx_find_free_chap_index()`, `qla4xxx_get_chap_list()`, `qla4xxx_is_chap_active()`, `qla4xxx_delete_chap()`, and `qla4xxx_set_chap_entry()`.
- Stats helpers `qla4xxx_get_host_stats()` and `qla4xxx_conn_get_stats()` DMA-read firmware management counters and translate endian fields into kernel iSCSI stats structures.
- Interface helpers expose and update IPv4, IPv6, VLAN, TCP, and iSCSI defaults through `qla4xxx_get_iface_param()`, `qla4xxx_set_ipv4()`, `qla4xxx_set_ipv6()`, `qla4xxx_set_iscsi_param()`, and `qla4xxx_iface_set_param()`.
- Endpoint/session/connection lifecycle is handled by `qla4xxx_ep_connect()`, `qla4xxx_ep_poll()`, `qla4xxx_ep_disconnect()`, `qla4xxx_get_ep_param()`, `qla4xxx_session_create()`, `qla4xxx_session_destroy()`, `qla4xxx_conn_create()`, `qla4xxx_conn_bind()`, `qla4xxx_conn_start()`, and `qla4xxx_conn_destroy()`.
- Task callbacks `qla4xxx_alloc_pdu()`, `qla4xxx_task_xmit()`, `qla4xxx_task_work()`, and `qla4xxx_task_cleanup()` implement passthrough iSCSI PDU buffers. SCSI-command transmit through this task path is explicitly unsupported.
- SCSI I/O path helpers include `qla4xxx_get_new_srb()`, `qla4xxx_srb_free_dma()`, `qla4xxx_srb_compl()`, and `qla4xxx_queuecommand()`.
- Recovery path helpers include `qla4xxx_timer()`, `qla4_8xxx_watchdog()`, `qla4xxx_cmd_wait()`, `qla4xxx_hw_reset()`, `qla4xxx_soft_reset()`, `qla4xxx_abort_active_cmds()`, `qla4xxx_dead_adapter_cleanup()`, `qla4xxx_fail_session()`, and `qla4xxx_recover_adapter()`.
- Work/event APIs `qla4xxx_post_aen_work()`, `qla4xxx_post_ping_evt_work()`, and `qla4xxx_do_work()` bridge driver events to libiscsi host/ping completion events.
- Boot and flashnode sysfs helpers include `qla4xxx_setup_boot_info()`, `qla4xxx_sysfs_ddb_add()`, `qla4xxx_sysfs_ddb_apply()`, `qla4xxx_sysfs_ddb_login()`, `qla4xxx_sysfs_ddb_logout_sid()`, `qla4xxx_sysfs_ddb_logout()`, `qla4xxx_sysfs_ddb_get_param()`, `qla4xxx_sysfs_ddb_set_param()`, `qla4xxx_sysfs_ddb_delete()`, and `qla4xxx_sysfs_ddb_export()`.
- `qla4xxx_build_ddb_list()` builds sessions from firmware DDBs, runs SendTargets entries, creates normal target sessions, and schedules login.
- `qla4xxx_probe_adapter()` is the visible PCI probe callback body for host allocation, per-ASIC operation selection, resource mapping, memory allocation, SCSI host registration, firmware initialization, workqueue/timer/IRQ setup, boot/sysfs/DDB discovery, CHAP cache creation, and iface creation.

## Major Control Flow

### Probe And Initialization

`qla4xxx_probe_adapter()` starts by enabling the PCI device and allocating an iSCSI/SCSI host using `qla4xxx_driver_template`. It zeroes `struct scsi_qla_host`, stores PCI/host identity, and selects an ISP operation vector based on the PCI device family. For 8022 it also fills legacy interrupt register descriptors; for 8032/8042 it selects the 83xx table. 80xx devices initialize hardware locking state, derive `pf_bit`, and request fundamental reset support.

Probe then maps hardware resources through `ha->isp_ops->iospace_config()`, configures DMA addressing, initializes mutexes, spinlocks, completions, and the deferred work list, allocates queue/SRB/CHAP/DDB DMA memory with `qla4xxx_mem_alloc()`, configures SCSI host limits, and calls `scsi_add_host()`.

For 80xx adapters, probe reads flash information and, for 83xx/84xx, reset templates and IDC dont-reset policy. It calls `qla4xxx_initialize_adapter(INIT_ADAPTER)`, retrying initialization after chip reset unless the hardware enters failed state or 80xx retry rules reject further attempts. After the adapter is online it creates ordered DPC and task workqueues, requests legacy 40xx IRQs if needed, saves PCI state, enables interrupts, starts the one-second timer, marks `AF_INIT_DONE`, creates 8xxx sysfs attributes, records the driver version in firmware, sets up boot info, schedules flash DDB sysfs export, builds the DDB/session list, logs into flash DDB sessions, waits for boot target login responses, creates the CHAP cache, and creates IPv4/IPv6 iSCSI ifaces based on firmware IP config.

Failure paths unwind with `scsi_remove_host()`, `qla4xxx_free_adapter()`, `scsi_host_put()`, and `pci_disable_device()`. Later remove-time cleanup is outside this chunk.

### SCSI Command Path

`qla4xxx_queuecommand()` obtains the `ddb_entry` from `cmd->device->hostdata`, checks PCI EEH state, session existence, libiscsi readiness, reset/DPC flags, online/link/loopback state, and IDC/ACB transition flags. If the command can run, it allocates an SRB from `ha->srb_mempool`, stores it in `qla4xxx_cmd_priv(cmd)->srb`, and submits through `qla4xxx_send_command_to_isp()`. Failures before submission either complete the command with a SCSI result or return `SCSI_MLQUEUE_HOST_BUSY`. Completion frees DMA mappings, clears the command-private SRB pointer, returns the SRB to the mempool, and calls `scsi_done()`.

### iSCSI Endpoint, Session, And Connection Flow

Userspace endpoint connect allocates an `iscsi_endpoint` with driver private `struct qla_endpoint`, copies IPv4/IPv6 destination sockaddr storage, and stores the SCSI host. Poll reports ready only when `adapter_up(ha)` and no DDB list build is pending. Endpoint get-param reports connection address/port through libiscsi helpers.

`qla4xxx_session_create()` allocates a firmware DDB index with `qla4xxx_get_ddb_index()`, creates a libiscsi session whose target id is that DDB index, initializes the `ddb_entry`, installs callbacks (`qla4xxx_unblock_ddb`, `qla4xxx_ddb_change`), sets session recovery timeout, stores the entry in `ha->fw_ddb_index_map`, and increments `ha->tot_ddbs`. `qla4xxx_conn_bind()` binds the libiscsi connection and looks up the endpoint from `transport_fd`. `qla4xxx_conn_start()` rejects duplicate firmware-backed sessions by IQN/IP/port, writes DDB params to firmware, opens the connection, and moves DDB state toward login in process. Destroy paths log out, wait for firmware DDB inactive/failed state, clear the DDB, free index mappings, and tear down the libiscsi session.

Flash DDB sessions are built differently by `qla4xxx_sess_conn_setup()`: the driver creates a session with `INVALID_ENTRY`, immediately drops the module reference taken by iscsi setup to allow seamless unload while sessions exist, creates a connection and synthetic endpoint from firmware DDB data, copies firmware parameters into libiscsi session/conn fields, and on reset blocks the session while setting relogin flags.

### Interface Parameter Updates

Network/interface get-param reads from `ha->ip_config` and formats IPv4, IPv6, VLAN, MTU, port, state, TCP options, DHCP/vendor, IPv6 neighbor discovery, and iSCSI defaults. Setter flow allocates an `addr_ctrl_blk`, obtains the current IFCB from firmware, applies netlink attributes to the control block, writes the IFCB to flash, disables ACB, waits for `disable_acb_comp`, zeroes reserved ACB fields with `qla4xxx_initcb_to_acb()`, applies the ACB with `qla4xxx_set_acb()`, then refreshes the local cached IFCB through `qla4xxx_update_local_ifcb()`.

`qla4xxx_set_ipv4()` accepts only iface number 0 for IPv4. `qla4xxx_set_ipv6()` accepts iface 0 for global/link-local/router/autocfg and iface 1 only for the second global IPv6 address. Enabling/disabling iface protocol bits also creates or destroys the corresponding iSCSI iface objects.

### CHAP And Credentials

The CHAP cache is read from flash into coherent DMA memory and copied into `ha->chap_list`, with offset rules differing between 40xx and 80xx dual-port flash regions. CHAP operations are guarded by `ha->chap_sem` for cache mutations. Get/list operations expose valid-cookie records as `iscsi_chap_rec` values. Set parses netlink attributes, resolves local vs bidirectional CHAP type, checks existing entry type, refuses to modify active CHAP indices, finds a free non-reserved slot when the requested index is out of range, and delegates flash writing to `qla4xxx_set_chap()`. Delete refuses active CHAP records, invalidates the cookie in flash, and updates the cache.

Session get-param lazily populates username/password for failed flash DDB sessions by reading the CHAP table index, then delegates common parameters to libiscsi.

### Firmware DDB Discovery And Flashnode Sysfs

The driver treats firmware DDB entries with empty target names as SendTargets entries and named entries as normal targets. `qla4xxx_build_st_list()` collects firmware SendTargets DDBs and maps their firmware indices back to persistent flash indices. `qla4xxx_build_ddb_list()` waits for IP configuration, opens SendTargets DDBs, waits for discovery to finish, builds normal target sessions with `qla4xxx_build_nt_list()`, frees temporary lists, and frees transient DDB indices.

Duplicate detection uses tuple structures containing IQN, IP, port, TPGT, and optionally ISID. On initial adapter setup, `qla4xxx_is_flash_ddb_exists()` avoids duplicate normal targets and may update ISID variants when two targets share IQN/ISID but differ by IP or port. On reset, `qla4xxx_is_session_exists()` prevents rebuilding an existing session and instead updates discovery parent index information.

Flashnode sysfs export creates session/connection sysfs objects for persistent flash DDBs, marks boot targets, and maps firmware DDB fields into sysfs objects. User-created flashnodes begin as nonpersistent, are initialized from a default IPv4/IPv6 DDB, and become persistent when `qla4xxx_sysfs_ddb_apply()` writes a valid cookie to flash. Login of a flashnode either runs SendTargets discovery (`qla4xxx_ddb_login_st()`) or creates/logs in a normal target session (`qla4xxx_ddb_login_nt()`). Logout refuses boot targets and SendTargets logout through the flashnode API, disables relogin, logs out/clears firmware DDB state, destroys the synthetic endpoint/session, and frees DDB mappings. Delete invalidates the flash cookie unless the entry was nonpersistent, then destroys flashnode sysfs objects.

### Timer, DPC, Recovery, And Relogin

`qla4xxx_start_timer()` installs `qla4xxx_timer()` to run every second. The timer checks flash DDB relogin timers, skips work during EEH, performs a PCI config read to trigger EEH detection, runs the 80xx watchdog, checks 40xx heartbeat timeout, and wakes the DPC workqueue when work list entries or DPC flags are pending.

`qla4_8xxx_watchdog()` monitors 80xx/83xx/84xx temperature, device state, need-reset/need-quiescent states, and firmware heartbeat. It sets DPC flags and wakes DPC rather than performing heavyweight recovery in interrupt/timer context.

`qla4xxx_do_dpc()` exits before `AF_INIT_DONE` or during EEH, posts deferred AEN/ping events, handles 80xx unrecoverable/quiescent/IDC/ACB flags, performs adapter recovery for reset flags unless dont-reset policy applies, processes AENs, obtains DHCP IP addresses, performs relogin, handles link changes, and exports flash DDB sysfs entries. Link-up DPC either builds the pending DDB list and logs in flash DDBs or relogins all devices; link-down blocks all sessions.

`qla4xxx_recover_adapter()` blocks SCSI requests, clears online/link state, marks reset active, fails/block sessions, chooses stop-firmware vs full chip reset depending on hardware and DPC flags, waits for commands unless firmware recovery is active, flushes DDB-change AENs, aborts active commands, reinitializes the adapter, schedules retry reset attempts, marks dead adapters when retries are exhausted, reenables interrupts if online, unblocks SCSI requests, and clears reset-active state.

### Memory And Register Resources

`qla4xxx_mem_alloc()` allocates one coherent block for request ring, response ring, and shadow registers, with alignment adjusted to RISC queue requirements. It also creates an SRB mempool backed by the global `srb_cachep`, a CHAP DMA pool, and a firmware DDB DMA pool. `qla4xxx_mem_free()` frees these resources, unmaps the appropriate register BAR mapping for 40xx/8022/8032/8042, frees reset templates and firmware dumps, and releases PCI regions.

40xx register mapping uses BAR 1 MMIO after validating BAR 0 PIO and BAR 1 MMIO resources. 80xx mapping requests PCI regions, ioremaps BAR 0, and derives the 82xx or 83xx register base and doorbell information from the mapped BAR and PCI function.

## State And Data Ownership

- `qla4xxx_version_str` and `srb_cachep` are file-scope globals used by module init/exit outside this chunk and by adapter memory allocation inside this chunk.
- Module parameter globals affect runtime behavior across this chunk: `ql4xdisablesysfsboot`, `ql4xdontresethba`, `ql4xextended_error_logging`, `ql4xenablemsix`, `ql4xmaxqdepth`, `ql4xqfulltracking`, `ql4xsess_recovery_tmo`, `ql4xmdcapmask`, and `ql4xenablemd`.
- `struct scsi_qla_host` is the central adapter state. This chunk mutates flags such as `AF_ONLINE`, `AF_INIT_DONE`, `AF_LINK_UP`, `AF_LOOPBACK`, `AF_EEH_BUSY`, `AF_BUILD_DDB_LIST`, and `AF_ST_DISCOVERY_IN_PROGRESS`; DPC flags such as `DPC_RESET_HA`, `DPC_RETRY_RESET_HA`, `DPC_RELOGIN_DEVICE`, `DPC_RESET_HA_FW_CONTEXT`, `DPC_RESET_HA_INTR`, `DPC_AEN`, `DPC_LINK_CHANGED`, `DPC_HA_UNRECOVERABLE`, `DPC_HA_NEED_QUIESCENT`, `DPC_POST_IDC_ACK`, `DPC_RESTORE_ACB`, and `DPC_SYSFS_DDB_EXPORT`; and hardware/session fields including `fw_ddb_index_map`, `ddb_idx_map`, queue pointers, `ip_config`, CHAP cache, workqueues, timers, and boot target metadata.
- `struct ddb_entry` bridges firmware DDB indices and libiscsi sessions. This chunk initializes its type (`FLASH_DDB` vs userspace/session-created), firmware state, relogin timers, callbacks, CHAP index, copied firmware DDB entry, session pointer, connection pointer, and flags such as `DF_RELOGIN`, `DF_BOOT_TGT`, and `DF_DISABLE_RELOGIN`.
- `ha->hardware_lock` protects active command/SRB and DDB map teardown paths. `ha->work_lock` protects `ha->work_list`. `ha->chap_sem` protects CHAP cache updates. `ha->mbox_sem` and completions coordinate mailbox/ACB interactions with lower-level mailbox code outside this chunk.
- Coherent DMA buffers are used for flash, firmware DDB, stats, ACB/IFCB, and passthrough PDU exchange. Several helpers allocate temporary coherent buffers per operation and free them before returning.
- `ha->dpc_thread` is an ordered workqueue for recovery and deferred event processing. `ha->task_wq` is allocated in probe and used by lower task completion paths outside this visible chunk.

## Dependencies

Kernel subsystems used directly include PCI, SCSI midlayer, libiscsi/iscsi_transport, iSCSI boot sysfs, DMA mapping/pools, workqueues, timers, completions, netlink attributes, inet address parsing/formatting, bit operations, vmalloc, mempools, and krefs.

Driver-local dependencies from headers and other source files include:

- Hardware/firmware operations: `qla4xxx_initialize_adapter()`, `qla4xxx_start_firmware()`, `qla4xxx_hw_reset()`, `qla4xxx_soft_reset()`, 82xx/83xx reset/start/interrupt/register helpers, IDC lock/unlock helpers, and 84xx ACB configuration.
- Mailbox/firmware DDB operations: `qla4xxx_get_fwddb_entry()`, `qla4xxx_set_ddb_entry()`, `qla4xxx_req_ddb_entry()`, `qla4xxx_clear_ddb_entry()`, `qla4xxx_conn_open()`, `qla4xxx_session_logout_ddb()`, `qla4xxx_set_param_ddbentry()`, `qla4xxx_process_aen()`, `qla4xxx_get_mgmt_data()`, `qla4xxx_get_default_ddb()`, `qla4xxx_flashdb_by_index()`, `qla4xxx_bootdb_by_index()`, and `qla4xxx_get_ip_state()`.
- CHAP helpers outside this chunk: `qla4xxx_get_chap_index()`, `qla4xxx_set_chap()`, `qla4xxx_get_chap_type()`, and `qla4xxx_get_uni_chap_at_index()`.
- Interrupt and IOCB helpers: `qla4xxx_request_irqs()`, `qla4xxx_free_irqs()`, `qla4xxx_send_command_to_isp()`, queue/complete IOCB callbacks, response queue processing, ping IOCB, and passthrough send `qla4xxx_send_passthru0()`.
- DDB change callbacks and relogin support: `qla4xxx_ddb_change()`, `qla4xxx_flash_ddb_change()`, `qla4xxx_login_flash_ddb()`, `qla4xxx_arm_relogin_timer()`, `qla4xxx_free_ddb()`, and `qla4xxx_free_ddb_index()`.
- Sysfs groups and bsg/minidump support: `qla4xxx_host_groups`, `qla4xxx_bsg_request()`, 8xxx minidump/sysfs helpers, and firmware dump allocation/freeing.

## Risks And Edge Cases

- `qla4xxx_session_create()` sets a bit in `ha->ddb_idx_map` before `iscsi_session_setup()`. If session setup fails, this function returns `NULL` without visibly clearing that bit in this chunk.
- `qla4xxx_get_chap_by_index()` and related CHAP bounds checks use `chap_index > max_chap_entries`; valid array indexing normally requires rejecting `>= max_chap_entries`.
- `qla4xxx_delete_chap()` computes a port-aware 80xx CHAP flash offset, but before writing it resets `offset` to `FLASH_CHAP_OFFSET | chap_tbl_idx * sizeof(...)`, which appears inconsistent with the read offset for non-40xx adapters.
- `qla4xxx_alloc_pdu()` maps outbound task data before allocating response/request coherent buffers. On allocation failure it frees coherent buffers but does not unmap `task_data->data_dma` in the visible error path.
- `qla4xxx_copy_from_fwddb_param()` allocates `conn->ipaddress`, `conn->redirect_ipaddr`, and optional `link_local_ipv6_addr`; if a later allocation or string switch fails, cleanup of earlier allocations is not visible in this function.
- `qla4xxx_get_ep_fwdb()` contains a TODO noting endpoint destruction on unload. It creates synthetic endpoints for firmware-backed DDB sessions, with destruction happening in logout paths visible here but full unload/remove behavior is outside this chunk.
- `qla4xxx_sess_conn_setup()` has several error exits after creating sessions/connections/endpoints; local teardown for partially created objects is not visible in this helper.
- Several setters copy string-like netlink values with fixed destination sizes or destination-derived lengths. For example, `ISCSI_FLASHNODE_PORTAL_TYPE` copies using `strlen(fnode_sess->portal_type)` rather than the incoming length, and IPv4 DHCP client/vendor IDs are copied then measured with `strlen()` after bounded copy.
- Bit clearing often uses expressions like `cpu_to_le16(~MASK)` or `cpu_to_le16(~MASK & 0xFFFF)`. These may be intentional for little-endian firmware fields, but they are easy to misread and depend on correct masking before endian conversion.
- Many sysfs and login/logout flows depend on firmware DDB state polling with timeouts. If firmware does not transition to inactive/failed or active states, the driver proceeds through timeout-dependent cleanup paths that may leave blocked sessions or pending relogin state.
- `qla4xxx_do_dpc()` is central and flag-driven. New flags or recovery paths must preserve ordering: post events, 80xx IDC/quiescent work, reset recovery, AEN/DHCP/relogin/link handling, then sysfs DDB export.
- Probe creates boot sysfs objects with repeated `scsi_host_get()` calls; failure paths use `scsi_host_put()` for the current failed creation, while previously created boot kobjects are expected to be destroyed by `iscsi_boot_destroy_kset()`.

## Unresolved Cross-Chunk References

- The file continues after this chunk with PCI remove, DDB destruction for remove, SCSI error handlers, host reset/context reset, PCI error recovery, device ID table, PCI driver registration, and module init/exit. Those sections determine final teardown symmetry for resources allocated in this chunk.
- `srb_cachep` is consumed by `qla4xxx_mem_alloc()` here, but creation/destruction of the cache is outside the line range.
- `qla4xxx_wait_for_hba_online()`, `qla4xxx_config_dma_addressing()`, `qla4xxx_sdev_init()`, `qla4xxx_eh_abort()`, `qla4xxx_eh_device_reset()`, `qla4xxx_eh_target_reset()`, and `qla4xxx_host_reset()` are declared or referenced in templates in this chunk, but their definitions are after line 8899.
- `qla4xxx_remove_adapter()` and helpers beginning near line 8906 are required to verify cleanup of boot ksets, flashnodes, ifaces, workqueues, timers, DDB sessions, endpoints, and PCI resources allocated by `qla4xxx_probe_adapter()`.
- Most firmware mailbox, IOCB, CHAP, DDB-change, interrupt, minidump, and 8xxx IDC helpers are declared in `ql4_glbl.h` and implemented in other qla4xxx source files. This chunk depends on their locking, return-code, and DMA-buffer contracts.
- The DPC reset paths call `qla4xxx_initialize_adapter()` and lower reset/start firmware functions whose side effects on `AF_ONLINE`, `AF_LINK_UP`, interrupt allocation, DDB maps, and firmware AEN queues are not defined in this chunk.
- Libiscsi and scsi_transport behavior is assumed for session/connection reference ownership, flashnode object lifetimes, endpoint reference accounting, and callbacks such as `iscsi_session_setup()`, `iscsi_session_teardown()`, `iscsi_conn_setup()`, `iscsi_destroy_endpoint()`, and `iscsi_destroy_all_flashnode()`.
