## `sources/bpf-next/drivers/scsi/scsi_transport_srp.c`
Purpose: implements the SCSI RDMA Protocol transport class glue for SRP hosts and remote ports, including sysfs attributes, rport lifecycle, reconnect/recovery timers, and transport template registration.

Important symbols/configuration:
- `struct srp_internal` wraps `scsi_transport_template`, transport function table `srp_function_template`, and attribute containers for host/rport sysfs.
- `srp_tmo_valid()` enforces timeout combinations for `reconnect_delay`, `fast_io_fail_tmo`, and `dev_loss_tmo`; exported for LLD/users.
- `srp_parse_tmo()` accepts integer seconds or `"off"` and maps off to `-1`; exported.
- Sysfs attrs: `port_id`, `roles`, `delete`, `state`, `reconnect_delay`, `failed_reconnects`, `fast_io_fail_tmo`, `dev_loss_tmo`.
- Rport state machine is guarded by `srp_rport_set_state()` and `rport->mutex`; legal transitions are intentionally restricted.

Dependencies:
- SCSI core transport/device APIs (`scsi_block_targets`, `scsi_target_unblock`, `shost_for_each_device`, transport containers/classes).
- Workqueue infrastructure via `system_long_wq` and delayed work items for reconnect / fail-fast / device-loss handling.
- LLD callbacks from `srp_function_template`: `reconnect`, `rport_delete`, `terminate_rport_io`, default timeout pointers, feature flags.

Integration role:
- `srp_attach_transport()` builds a transport template tailored to LLD capabilities, conditionally exposing sysfs controls.
- `srp_rport_add()` / `srp_rport_del()` publish/unpublish SRP remote ports as child devices of a `Scsi_Host`.
- `srp_reconnect_rport()` is the main recovery entrypoint: blocks queueing, invokes LLD reconnect, resets timers/state on success, or escalates failure state/timers on error.
- `srp_timed_out()` hooks SCSI timeout handling so blocked SRP devices can keep waiting when fast-fail/dev-loss are disabled.

Risks:
- Timer/state interactions are subtle: `store_reconnect_delay()`, `srp_reconnect_work()`, `__srp_start_tl_fail_timers()`, and `srp_stop_rport_timers()` all manipulate overlapping delayed work and require state/mutex discipline.
- `store_srp_rport_delete()` and `rport_dev_loss_timedout()` call into LLD deletion logic; teardown ordering with host removal is sensitive.
- `shost_to_rport()` assumes at most one SRP rport child and warns otherwise.

Study notes:
- Read `srp_reconnect_rport()` together with `__rport_fail_io_fast()` and `__srp_start_tl_fail_timers()`; that is the recovery policy core.
- Host-private `shost_data` is used only for `next_port_id`, initialized by `srp_host_setup()`.

## `sources/bpf-next/drivers/scsi/scsicam.c`
Purpose: legacy SCSI CAM/BIOS geometry helpers used for partition-table parsing and `HDIO_GETGEO`-style CHS reporting.

Important symbols/configuration:
- `scsi_bios_ptable()` reads sector 0 from `gendisk->part0->bd_mapping` and copies the 66-byte MBR partition table region at offset `0x1be`.
- `scsi_partsize()` parses DOS partition entries, picks the partition with the largest ending cylinder, and infers `[heads, sectors, cylinders]` if logical and physical end addresses match.
- `setsize()` computes a near-optimal INT 13h mapping bounded by 1024 cylinders and 62 sectors/track.
- `scsicam_bios_param()` is the exported public helper: partition-table inference first, then synthesized geometry fallback, then oversized-disk fallback geometries (`255/63` or `64/32`).

Dependencies:
- Block cache/pagecache read path via `read_mapping_folio()`.
- DOS partition structures from `<linux/msdos_partition.h>`.
- Unaligned helpers for MBR fields.

Integration role:
- Called by disk drivers such as `sd.c` when host-specific BIOS geometry is unavailable.
- Pure helper module; no device registration or state.

Risks:
- Assumes MBR partitioning and DOS CHS semantics; GPT/modern media do not provide meaningful geometry.
- Uses raw cast for boot signature check (`*(unsigned short *)(buf + 64)`), though data is copied into kmalloc memory so alignment is usually safe on common architectures; still older style than the rest of the file.
- Geometry is advisory/compatibility-only, not actual physical layout.

Study notes:
- `geom` ordering differs by comment/function: `scsi_partsize()` documents `[hds, cylinders, sectors]` but assigns `geom[0]=heads`, `geom[1]=sectors`, `geom[2]=cylinders`; `scsicam_bios_param()` and `sd_getgeo()` use the latter convention.

## `sources/bpf-next/drivers/scsi/sd.c`
Purpose: primary SCSI disk block driver. It probes SCSI disk-like devices, builds/tears down `gendisk`, translates block requests into SCSI CDBs, revalidates media/capacity/features, exposes sysfs knobs, handles power management, persistent reservations, integrity/provisioning/zoned support, and completion/error policy.

Important symbols/configuration:
- Driver/module identity: `sd_template` (`struct scsi_driver`), `sd_fops`, `sd_disk_class`, block major registration via `sd_major()`.
- Request setup path:
  - `sd_init_command()` dispatches by `req_op`.
  - `sd_setup_read_write_cmnd()` is the main data-path encoder; chooses READ/WRITE 6/10/16/32 or `WRITE_ATOMIC_16`.
  - Special commands: `sd_setup_unmap_cmnd()`, `sd_setup_write_same10/16_cmnd()`, `sd_setup_write_zeroes_cmnd()`, `sd_setup_flush_cmnd()`.
  - `sd_uninit_command()` frees special payload pages from mempools.
- Queue/config helpers:
  - `sd_config_discard()`, `sd_config_write_same()`, `sd_config_atomic()`, `sd_set_flush_flag()`.
  - `sd_disable_discard()` / `sd_disable_write_same()` dynamically degrade features after command failures.
- Revalidation path:
  - `sd_revalidate_disk()` orchestrates spinup, capacity reads, VPD/mode page parsing, queue limit updates, and zoned revalidation.
  - Supporting readers: `sd_read_capacity()`, `sd_read_write_protect_flag()`, `sd_read_cache_type()`, `sd_read_block_limits()`, `sd_read_block_characteristics()`, `sd_read_block_provisioning()`, `sd_read_write_same()`, `sd_read_security()`, `sd_read_cpr()`, `sd_read_io_hints()`, `sd_read_app_tag_own()`.
- Completion/error path:
  - `sd_done()` interprets sense, adjusts completed bytes, disables unsupported provisioning ops on `ILLEGAL_REQUEST`, and delegates zoned completion.
  - `sd_eh_reset()` / `sd_eh_action()` track repeated medium-access timeouts and can offline a disk.
- Admin/sysfs:
  - Cache, start/stop policy, protection, provisioning, zeroing mode, retries, write-same limits, zoned capability, etc.
- Persistent reservations:
  - `sd_pr_*` helpers wrap `PERSISTENT_RESERVE_{IN,OUT}` and translate SCSI results to block PR status.

Dependencies:
- SCSI core command execution and mode/VPD helpers (`scsi_execute_cmd`, `scsi_mode_sense`, `scsi_report_opcode`, `scsi_get_vpd_page`).
- Block layer queue limits, `gendisk`, PM runtime, discard/write-zeroes/zone APIs, PR ops.
- Optional integrations: Opal (`CONFIG_BLK_SED_OPAL`), DIF/DIX (`sd_dif.c`), zoned block support (`sd_zbc.c`).

Integration role:
- `sd_probe()` allocates `struct scsi_disk`, binds it to the SCSI device and request queue, revalidates, configures runtime PM, and publishes the block disk.
- `sd_remove()`, `sd_shutdown()`, suspend/resume methods flush cache and optionally stop/start media according to per-device policy flags.
- Exports helper logging functions `sd_print_sense_hdr()` and `sd_print_result()` used within this subsystem.

Risks:
- Very stateful feature negotiation: queue limits depend on capacity, provisioning VPD, block limits, mode pages, zoned properties, and protection mode; wrong ordering would misconfigure the queue.
- Completion path intentionally mutates device capability flags after runtime command rejection (`UNMAP`, `WRITE SAME`); feature fallback is dynamic and request-visible.
- `sd_setup_read_write_cmnd()` mixes alignment checks, last-sector quirks, integrity setup, CDL hints, atomic writes, and CDB selection; changes here are high regression risk.
- Suspend/shutdown paths rely on policy booleans (`manage_*`, `allow_restart`, `WCE`, `media_present`) and ignore some failures intentionally to not block power transitions.
- `sd_probe()` cleanup paths are nontrivial because `disk_dev`, `gendisk`, IDA index, large-page pool users, and autopm references have different lifetimes.

Study notes:
- The core control-flow spine is `sd_probe()` -> `sd_revalidate_disk()` -> request path (`sd_init_command()` / `sd_done()`).
- Revalidation first updates queue limits in a frozen transaction, then sets capacity, then may query concurrent positioning ranges and zoned metadata once capacity is visible.
- Host- and device-level quirks are pervasive: `fix_capacity`, `guess_capacity`, `no_write_same`, `broken_fua`, `skip_ms_page_*`, `read_before_ms`, `last_sector_bug`, `no_read_capacity_16`, etc.

## `sources/bpf-next/drivers/scsi/sd.h`
Purpose: internal header for the SCSI disk driver family, defining shared constants, `struct scsi_disk`, logging helpers, block-size conversion helpers, and zoned/DIF hook declarations.

Important symbols/configuration:
- Timeouts and retry constants: `SD_TIMEOUT`, `SD_MOD_TIMEOUT`, `SD_FLUSH_TIMEOUT_MULTIPLIER`, `SD_WRITE_SAME_TIMEOUT`, `SD_MAX_RETRIES`, `SD_MAX_MEDIUM_TIMEOUTS`.
- Transfer and feature limits: `SD_BUF_SIZE`, `SD_LAST_BUGGY_SECTORS`, `SD_DEF_XFER_BLOCKS`, `SD_MAX_XFER_BLOCKS`, `SD_MAX_WS10_BLOCKS`, `SD_MAX_WS16_BLOCKS`.
- Feature enums:
  - Provisioning modes `SD_LBP_*`.
  - Zeroing modes `SD_ZERO_*`.
- `struct scsi_disk` is the central per-disk state container: device/disk pointers, zoned info, capacities and limits, provisioning/atomic/write-same parameters, runtime booleans/bitfields, and PM/error counters.
- Inline helpers:
  - `scsi_disk(disk)` and `to_scsi_disk(obj)`.
  - `scsi_medium_access_command()` classifies commands relevant for medium-access timeout logic.
  - `logical_to_sectors()`, `logical_to_bytes()`, `bytes_to_logical()`, `sectors_to_logical()` assume sector size is a power of two.

Dependencies:
- Depends on SCSI opcode constants and block layer types.
- Optional zoned functions are either declared or stubbed out behind `CONFIG_BLK_DEV_ZONED`.

Integration role:
- Shared contract across `sd.c`, `sd_dif.c`, and `sd_zbc.c`.
- Logging macros centralize device-name formatting and first-scan-only notices.

Risks:
- Many fields in `struct scsi_disk` are bitfields and small integers; callers rely on them being initialized/reset consistently during probe and revalidate.
- Conversion helpers use `ilog2(sdev->sector_size)` and therefore require validated power-of-two logical block sizes.

Study notes:
- This header is the map for `sd.c`: nearly every state mutation in the driver lands in one of these fields.
- Zoned support is intentionally compiled out cleanly via stubs, so callers can invoke zoned helpers unconditionally.

## `sources/bpf-next/drivers/scsi/sd_dif.c`
Purpose: configures block-layer integrity metadata exchange (DIF/DIX/T10 PI) for SCSI disks.

Important symbols/configuration:
- `sd_dif_config_host()` populates `queue_limits.integrity` based on disk protection type, HBA DIF/DIX capabilities, guard type, and ATO support.
- Chooses integrity checksum type from `scsi_host_get_guard()`: IP checksum vs CRC.
- Sets `BLK_INTEGRITY_REF_TAG`, `BLK_INTEGRITY_DEVICE_CAPABLE`, `metadata_size`, `pi_tuple_size`, and optional application-tag `tag_size`.

Dependencies:
- Block integrity API and T10 PI tuple definitions.
- SCSI host helpers `scsi_host_dif_capable()` / `scsi_host_dix_capable()`.

Integration role:
- Invoked from `sd_config_protection()` during disk revalidation; it prepares queue limits before they are committed.
- Complements `sd_setup_protect_cmnd()` in `sd.c`, which later encodes per-command protection operations.

Risks:
- Behavior depends on nuanced combinations of host DIF capability, host DIX capability for type 0 fallback, device `protection_type`, and disk `ATO` bit.
- If `ATO` is absent, the function returns before setting `tag_size` for device-capable integrity, which is intentional but easy to misread.

Study notes:
- This file is configuration-only; it does not build protection CDB fields itself.
- The fallback `!dix && host supports type0 DIX` path effectively enables metadata transport without device-side PI checking.

## `sources/bpf-next/drivers/scsi/sd_trace.h`
Purpose: defines tracepoints for zoned SCSI disk write-pointer preparation and completion updates.

Important symbols/configuration:
- `TRACE_SYSTEM sd`.
- `TRACE_EVENT(scsi_prepare_zone_append)` records target identity, target LBA, and requested write-pointer offset.
- `TRACE_EVENT(scsi_zone_wp_update)` records target identity, request sector, write-pointer offset, and `good_bytes`.
- `TRACE_INCLUDE_PATH ../../drivers/scsi` and `TRACE_INCLUDE_FILE sd_trace` support generated trace code inclusion.

Dependencies:
- Linux tracepoint infrastructure and `struct scsi_cmnd`.
- Included with `CREATE_TRACE_POINTS` from `sd_zbc.c`.

Integration role:
- Instrumentation for zoned I/O paths; useful for observing zone append preparation and write-pointer cache changes elsewhere in the zoned code.
- No executable logic itself; generates tracepoint definitions.

Risks:
- Trace ABI stability matters for tooling; field names/types are part of what userspace tracing scripts consume.
- This header assumes inclusion conventions are correct; moving it would require matching `TRACE_INCLUDE_PATH`.

Study notes:
- No call sites are visible in the provided subset, but this header is clearly tied to zoned support via `sd_zbc.c`.

## `sources/bpf-next/drivers/scsi/sd_zbc.c`
Purpose: implements SCSI Zoned Block Commands support for `sd`, including REPORT ZONES parsing, zone-management request setup, zoned capability validation, and queue/zoned-disk metadata configuration.

Important symbols/configuration:
- `sd_zbc_do_report_zones()` issues `ZBC_IN / REPORT ZONES`.
- `sd_zbc_report_zones()` is the block-layer callback that iterates zones and emits `blk_zone` records through `disk_report_zone()`.
- `sd_zbc_setup_zone_mgmt_cmnd()` prepares `ZBC_OUT` commands for reset/open/close/finish.
- `sd_zbc_complete()` quiets benign `ILLEGAL_REQUEST/ASC 0x24` failures on conventional zones.
- Validation helpers:
  - `sd_zbc_check_zoned_characteristics()` parses VPD page `0xb6`, enforces unconstrained reads, and handles constant zone start offset granularity.
  - `sd_zbc_check_capacity()` cross-checks READ CAPACITY vs REPORT ZONES and extracts zone size.
  - `sd_zbc_read_zones()` configures queue zoned limits before gendisk capacity is set.
  - `sd_zbc_revalidate_zones()` refreshes kernel zone metadata after capacity is known.

Dependencies:
- SCSI ZBC opcodes and VPD pages.
- Block zoned APIs (`blk_revalidate_disk_zones`, `disk_report_zone`, queue zoned flags/limits).
- `sd_trace.h` generates tracepoints for related zoned events.

Integration role:
- Called from `sd_init_command()` for zone-management request ops.
- Called from `sd_done()` for zoned completion post-processing.
- Revalidation hooks are invoked from `sd_revalidate_disk()` both before and after `set_capacity_and_notify()`.

Risks:
- Strict validation: non-power-of-two zone sizes, unsupported constrained-read devices, invalid zone-alignment methods, malformed REPORT ZONES replies, and gap zones without constant offsets all hard-fail support.
- Buffer sizing in `sd_zbc_alloc_report_buffer()` is constrained by queue max sectors, max segments, and inline bio vectors because REPORT ZONES cannot be split.
- `sd_zbc_report_zones()` carefully checks monotonic LBA progression and overflow (`start_lba + zone_length < start_lba`); this is parser hardening against bad devices.

Study notes:
- There are two zoned-info phases in `struct scsi_disk`: `early_zone_info` before capacity publication, `zone_info` after block-layer zone revalidation.
- Host-managed ZBC devices force 16-byte RW/SYNC commands and physical-block write granularity.

## `sources/bpf-next/drivers/scsi/sense_codes.h`
Purpose: canonical table of SCSI Additional Sense Code / Additional Sense Code Qualifier pairs mapped to human-readable strings.

Important symbols/configuration:
- Repeated `SENSE_CODE(0xNNNN, "...")` macro invocations; actual consumer macro definition is external.
- Covers broad ASC/ASCQ space including media, power, zoning, protection, encryption, resource, and enclosure-related conditions.
- Header comment cites T10 ASC list provenance.

Dependencies:
- Pure macro-data header; depends entirely on includer defining `SENSE_CODE`.

Integration role:
- Intended as a generated-like shared source of textual sense descriptions for error decoding elsewhere in the SCSI subsystem.

Risks:
- This is effectively a lookup-table ABI for diagnostics/logging; edits affect user-visible error strings.
- It is data-only and unsorted code-generation assumptions would matter to includers, but none are visible here.

Study notes:
- Zoned-specific codes visible here include examples like `0x2109` (“Attempt to access gap zone”), `0x2A16` (“Zone reset write pointer recommended”), `0x2C0D` (“Reset write pointer not allowed”), `0x3F17` (“Zone transition to full”), and resource exhaustion variants.

## `sources/bpf-next/drivers/scsi/ses.c`
Purpose: SCSI Enclosure Services driver. It binds enclosure-class devices, reads SES diagnostic pages, registers Linux enclosure devices/components, exposes slot controls/status, and associates end devices with enclosure slots via additional descriptors.

Important symbols/configuration:
- `struct ses_device` caches SES diagnostic pages 1, 2, and 10 plus parsed lengths/type counts.
- `ses_recv_diag()` / `ses_send_diag()` wrap RECEIVE/SEND DIAGNOSTIC with retry policy for unit attention / not ready.
- Page 2 helpers implement enclosure control/status operations:
  - `ses_get_fault()` / `ses_set_fault()`
  - `ses_get_locate()` / `ses_set_locate()`
  - `ses_get_status()`
  - `ses_get_power_status()` / `ses_set_power_status()`
  - `ses_set_active()`
- `ses_enclosure_callbacks` wires these into the generic enclosure subsystem.
- `ses_process_descriptor()` parses additional element descriptors, currently mainly SAS/FCP addressing and slot extraction.
- `ses_enclosure_data_process()` reads descriptive text (page 7) and additional descriptors (page 10) to create/register enclosure components and populate per-component scratch metadata.

Dependencies:
- Generic enclosure subsystem (`enclosure_register`, `enclosure_component_alloc/register`, `enclosure_add_device`, etc.).
- SCSI device/driver core and SAS transport helpers (`sas_get_address`).
- SES diagnostic page formats are parsed manually from byte buffers.

Integration role:
- `ses_probe()` only accepts `TYPE_ENCLOSURE`.
- `ses_interface` is a class interface that reacts to SCSI device add/remove events:
  - enclosure devices cause full SES registration (`ses_intf_add`).
  - ordinary devices may be matched into an existing enclosure by SAS address.
- `ses_intf_remove_enclosure()` / `ses_intf_remove_component()` undo enclosure associations and free cached page data.

Risks:
- Parsing is pointer-arithmetic heavy across variable-length SES pages (`page1`, `page2`, `page7`, `page10`); malformed firmware responses can truncate parsing and drop functionality.
- Page 2 is optional; many control/status accessors silently degrade when unsupported.
- `ses_set_page2_descriptor()` zeroes all page-2 descriptors except the selected one before sending; correctness relies on SES semantics and the cached page layout.
- Matching currently only meaningfully handles SAS/FCP-style descriptor content visible here; unsupported protocols are ignored.

Study notes:
- The driver has two layers: SCSI driver binding (`ses_template`) and a class interface that performs enclosure topology bookkeeping for both enclosure and member devices.
- Component numbering is only assigned for `ENCLOSURE_COMPONENT_DEVICE` and `ENCLOSURE_COMPONENT_ARRAY_DEVICE`; these are the actionable slots for most sysfs controls.
