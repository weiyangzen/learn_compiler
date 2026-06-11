## `sources/bpf-next/drivers/target/target_core_device.c`
- Purpose: core TCM device/LUN plumbing. This file maps incoming commands to `se_lun`/`se_device`, manages per-initiator LUN ACL entries (`se_dev_entry`), creates and configures devices via backend ops, and handles generic passthrough CDB routing.
- Important symbols: global `device_mutex` + `devices_idr` guard configured device enumeration; `lun0_hba`/`g_lun0_dev` back the virtual LUN0 path; `transport_lookup_cmd_lun()` and `transport_lookup_tmr_lun()` resolve frontend LUNs to runtime objects; `core_enable_device_list_for_node()` / `core_disable_device_list_for_node()` manage `se_dev_entry` lifetimes and UA updates; `target_alloc_device()`, `target_configure_device()`, `target_free_device()` are the generic backend lifecycle; `passthrough_parse_cdb()` selectively emulates REPORT LUNS and reservation commands.
- Dependencies/configuration: heavily depends on `target_core_internal.h` contracts, ALUA/PR/UA helpers, backend `target_backend_ops`, configfs/device release ordering, RCU, `percpu_ref`, `kref`, and per-cpu stats structures.
- Integration role: this is the bridge between configfs-created topology and live I/O execution. Fabric code populates ACL/LUN mappings, then command paths here attach `se_cmd` to the correct `se_lun`/`se_device` and enforce RO / virtual-LUN0 semantics.
- Risks: object lifetime is subtle. `se_lun` access mixes RCU with `percpu_ref_tryget_live()`, and `se_dev_entry` removal waits on `pr_kref` completion before `call_rcu()`. Mapping replacement during dynamic-to-explicit ACL conversion is easy to break. `target_configure_device()` inserts into `devices_idr` before full setup, so callers must honor `target_dev_configured()`.
- Study notes: virtual LUN0 is intentionally read-only except device-to-host / no-data commands; `se_dev_align_max_sectors()` rounds hardware limits down to page-aligned transfer sizes; `target_to_linux_sector()` converts target block units to 512-byte Linux sectors; passthrough reservation behavior depends on both `emulate_pr` and `TRANSPORT_FLAG_PASSTHROUGH_PGR`.

## `sources/bpf-next/drivers/target/target_core_fabric_configfs.c`
- Purpose: generic configfs scaffolding for target fabrics. It builds the WWN/TPG/LUN/NP/ACL/mapped-LUN tree and wires configfs link/unlink/release callbacks into target-core operations.
- Important symbols: `TF_CIT_SETUP*` macros populate `config_item_type` objects in `struct target_fabric_configfs`; `target_fabric_mappedlun_link()` and `target_fabric_port_link()` are the key symlink handlers; `target_fabric_make_*()` functions create mapped LUNs, node ACLs, network portals, LUNs, TPGs, and WWNs; `target_fabric_tpg_base_enable_*` and `_rtpi_*` expose TPG enablement and RTPI control.
- Dependencies/configuration: depends on fabric-driver callbacks in `tf->tf_ops` (`fabric_make_*`, `fabric_drop_*`, `fabric_post_link`, `fabric_enable_tpg`, attr tables), plus core helpers such as `core_dev_add_lun()`, `core_dev_add_initiator_node_lun_acl()`, `core_tpg_add_initiator_node_acl()`, and ALUA/stat setup helpers.
- Integration role: this is the control-plane entrypoint. User-created configfs objects eventually call into `target_core_device.c` and TPG helpers to create runtime LUN mappings and backend attachments.
- Risks: configfs lifetimes are multi-stage and easy to misread. Many drop paths only remove default groups and rely on later `.release` callbacks for the actual free. Link validation is strict: mapped-LUN symlinks must stay within the same WWN/TPG. `target_fabric_port_link()` rejects partially configured devices using `target_dev_configured()`.
- Study notes: mapped-LUN write-protect defaults come either from an existing dynamic ACL mapping or the fabric’s production-mode write-protect check; TPG `rtpi` cannot be changed while enabled; the “statistics” and “fabric_statistics” groups are placeholders whose default subgroups are populated by target-core or fabric-specific code.

## `sources/bpf-next/drivers/target/target_core_fabric_lib.c`
- Purpose: transport-ID encode/decode helpers for persistent reservations across supported fabrics: SAS, FCP, SBP, SRP, and iSCSI.
- Important symbols: `target_get_pr_transport_id_len()`, `target_get_pr_transport_id()`, and `target_parse_pr_out_transport_id()` are the exported dispatchers; per-protocol helpers convert between `se_node_acl->initiatorname` text and SPC TransportID wire format.
- Dependencies/configuration: depends on `se_node_acl`, `se_portal_group->proto_id`, `t10_pr_registration`, SCSI protocol IDs, and kernel hex helpers (`hex2bin`, `bin2hex`, unaligned accessors).
- Integration role: PR code elsewhere can stay protocol-agnostic and call these helpers to serialize/parse initiator identifiers for reservation state exchange and validation.
- Risks: format assumptions are strict. SAS expects `naa.` prefix, FCP expects colon-separated hex WWPN text, SRP accepts optional `0x`, and iSCSI parsing mutates the input buffer in place by inserting `'\0'` at `",i,0x"`. Invalid formatting returns errors or false, so bad initiator naming will break PR interoperability.
- Study notes: most transports use fixed 24-byte IDs; iSCSI is the special case with variable length, 4-byte alignment, and optional ISID-based format-code `01b`. `iscsi_parse_pr_out_transport_id()` also lowercases hexadecimal ISID characters before comparison.

## `sources/bpf-next/drivers/target/target_core_file.c`
- Purpose: FILEIO backend implementation that exposes a regular file or block-backed file as a target device, including read/write, cache sync, write same, discard, and optional PI sidecar-file handling.
- Important symbols/configuration: `FD_DEV()` casts `se_device`; backend entrypoints are `fd_attach_hba()`, `fd_alloc_device()`, `fd_configure_device()`, `fd_destroy_device()`, and `fd_free_device()`; I/O paths split across `fd_execute_rw_aio()`, `fd_execute_rw_buffered()`, `fd_execute_sync_cache()`, `fd_execute_write_same()`, `fd_execute_unmap()`. Configfs parameters parsed by `fd_set_configfs_dev_params()` are `fd_dev_name=`, `fd_dev_size=`, `fd_buffered_io=1`, and `fd_async_io=1`.
- Dependencies/configuration: uses VFS file APIs (`filp_open`, `vfs_iter_read/write`, `vfs_fsync_range`, `fallocate`), block helpers when the backing inode is `S_ISBLK`, SBC helpers for CDB parsing and DIF verification, and backend registration via `transport_backend_register(&fileio_ops)`.
- Integration role: plugs into the generic backend/HBA framework from `target_core_hba.c` and generic device lifecycle in `target_core_device.c`; from the SCSI layer’s perspective it is an SBC device with configurable caching/unmap behavior.
- Risks: semantics differ sharply between block-backed and plain-file backends. Buffered mode disables `O_DSYNC` and risks acknowledged write loss unless initiators use FUA / SYNCHRONIZE CACHE. Short non-block reads are zero-filled to avoid leaking stale memory after truncation. Async path assumes `read_iter`/`write_iter` support and uses `IOCB_DIRECT`. PI emulation is only for non-block files via an extra `.protection` file.
- Study notes: `fd_get_blocks()` recomputes size from the live inode for block backends; UNMAP uses discard for block devices and hole-punching for regular files; WRITE SAME is implemented by repeating one block-sized SGL entry across `nolb` bvecs; `fd_exec_cmd_ops` is the SBC dispatch table for this backend.

## `sources/bpf-next/drivers/target/target_core_file.h`
- Purpose: FILEIO backend constants and private object layouts.
- Important symbols/configuration: `FD_VERSION`, size limits like `FD_MAX_DEV_NAME`, `FD_MAX_DEV_PROT_NAME`, `FD_BLOCKSIZE`, `FD_MAX_BYTES`, and flags `FBDF_HAS_PATH`, `FBDF_HAS_SIZE`, `FDBD_HAS_BUFFERED_IO_WCE`, `FDBD_HAS_ASYNC_IO`. `struct fd_dev` stores parsed config, live `struct file *` handles, derived sizing, and the embedded `struct se_device`. `struct fd_host` tracks per-HBA device numbering.
- Dependencies: includes `target_core_base.h`; object layouts are consumed directly by `target_core_file.c`.
- Integration role: backend-private ABI between generic target core and the FILEIO implementation.
- Risks: `FD_MAX_BYTES` is tied to iovec count assumptions in VFS I/O paths; `fd_dev_name` and protection-path sizing are fixed-length buffers, so truncation behavior matters in parameter parsing.
- Study notes: `fd_table_count` exists in `struct fd_dev` but is not used in the visible implementation, so it may be legacy or used elsewhere.

## `sources/bpf-next/drivers/target/target_core_hba.c`
- Purpose: generic backend registry and HBA allocation/destruction.
- Important symbols: global `backend_list` under `backend_mutex`; global `hba_list` under `hba_lock`; `transport_backend_register()` / `target_backend_unregister()` manage backend plugins; `core_alloc_hba()` resolves a backend by name, gets its module reference, calls `attach_hba()`, and publishes the HBA; `core_delete_hba()` tears it down; `target_sense_desc_format()` picks sense format based on exported block count.
- Dependencies/configuration: relies on `target_backend_ops`, module refcounting, `target_setup_backend_cits()`, and backend-provided `attach_hba`/`detach_hba`.
- Integration role: this is the common entrypoint for storage backends like FILEIO and IBLOCK. It creates the backend-specific HBA objects that later host `se_device` instances.
- Risks: backend lookup returns with a module reference already taken; any new failure path in `core_alloc_hba()` must preserve matching `module_put()`. `target_backend_unregister()` uses `rcu_barrier()` before freeing the backend wrapper, which matters because backend `free_device()` implementations may defer frees via RCU.
- Study notes: duplicate backend names are rejected at registration time; HBA IDs and backend list membership are separate from `hba_index`, which comes from `scsi_get_new_index()`.

## `sources/bpf-next/drivers/target/target_core_iblock.c`
- Purpose: IBLOCK backend implementation that exports a Linux block device as a target LUN, using bios for data path and optional block-layer PR passthrough.
- Important symbols/configuration: lifecycle via `iblock_alloc_device()`, `iblock_configure_device()`, `iblock_destroy_device()`, `iblock_free_device()`; I/O core is `iblock_execute_rw()` with `iblock_req` completion tracking, `iblock_get_bio()`, `iblock_bio_done()`, and `iblock_submit_bios()`; sync/unmap/write-same handlers map to block-layer operations; configfs parameters are `udev_path=`, `readonly=`, `exclusive=`, with ignored `force=` for compatibility.
- Dependencies/configuration: uses block layer APIs (`bdev_file_open_by_path`, `bio_alloc_bioset`, `submit_bio`, discard/zeroout, integrity payloads), SBC parsing, and block PR ops (`pr_register`, `pr_reserve`, `pr_read_keys`, etc.) when passthrough is enabled.
- Integration role: high-performance block backend for target core. It exposes block-queue characteristics into `se_dev_attrib`, supports plugging for batching, and can map native block integrity / PR capabilities upward.
- Risks: the RW loop assumes `bio_add_page()` will eventually accept each SGL entry; the in-code comment notes huge-page-like segment sizing could cause pathological behavior. Completion accounting is subtle: `pending` starts at 2 so the submitter’s final `iblock_complete_cmd(...OK)` drops one reference and bios drop the rest. PR passthrough only works if the underlying block device implements `pr_ops`.
- Study notes: `target_configure_write_atomic_from_bdev()` and integrity probing feed advanced capabilities into `dev_attrib`; WRITE SAME prefers `blkdev_issue_zeroout()` when the payload is all zeroes; `iblock_get_blocks()` rescales capacity when advertised target block size differs from backing logical block size.

## `sources/bpf-next/drivers/target/target_core_iblock.h`
- Purpose: IBLOCK backend constants and private data structures.
- Important symbols/configuration: `IBLOCK_VERSION`, `IBLOCK_MAX_CDBS`, `IBDF_HAS_UDEV_PATH`, `IBD_PLUGF_PLUGGED`; `struct iblock_req` carries completion/error accounting; `struct iblock_dev_plug` wraps a block-layer plug; `struct iblock_dev` stores block-device state, bioset, open file, access-mode flags, and per-CPU plug array around the embedded `se_device`.
- Dependencies: includes block-layer headers and `target_core_base.h`; layout is consumed directly by `target_core_iblock.c`.
- Integration role: backend-private state carrier for the IBLOCK transport.
- Risks: `ibd_plug` is sized per CPU, so callers depend on the “one work item per CPU per device” assumption documented in `iblock_plug_device()`. `ibd_exclusive` defaults true, affecting how the backend claims block devices.
- Study notes: `iblock_req` uses both `refcount_t` and `atomic_t`, matching the multi-bio completion model in the implementation.

## `sources/bpf-next/drivers/target/target_core_internal.h`
- Purpose: internal cross-file interface for the target core subset shown here.
- Important symbols/configuration: defines `struct target_backend` and `struct target_fabric_configfs`, which hold all backend/fabric configfs `config_item_type` instances. It also centralizes prototypes for device, fabric, HBA, TPG, transport, stats, and xcopy helpers plus configfs root constants like `DB_ROOT_DEFAULT`.
- Dependencies: pulls in configfs/list/types plus public `target_core_base.h`. Many declarations correspond directly to functions implemented in the other files in this work item.
- Integration role: the shared “private header” binding backend registration, fabric configfs setup, runtime command/lun helpers, and support subsystems together without exposing them through the public target headers.
- Risks: this header is the contract surface for many subtle lifetime rules not encoded in types, especially around RCU callbacks (`target_tpg_free_lun`), device iteration, and ACL/LUN mapping. Changes here ripple widely.
- Study notes: useful map for navigating the subsystem. In this subset, the most relevant declarations tie `target_core_device.c`, `target_core_fabric_configfs.c`, `target_core_fabric_lib.c`, `target_core_hba.c`, and the FILEIO/IBLOCK backends together.
