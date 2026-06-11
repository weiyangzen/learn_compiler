## `sources/bpf-next/drivers/scsi/megaraid/megaraid_sas_base.c`

Purpose: primary MegaRAID SAS PCI/SCSI driver implementation. It owns controller discovery, firmware bring-up, IRQ setup, command framing/submission/completion, reset/OCR recovery, device enumeration, ioctl/sysfs management, suspend/resume, and teardown for both legacy MFI and newer Fusion-family adapters.

Important symbols/configuration:
- Module params shape runtime behavior: `max_sectors`, `msix_disable`, `msix_vectors`, `allow_vf_ioctls`, `throttlequeuedepth`, `resetwaittime`, `smp_affinity_enable`, `rdpq_enable`, `dual_qdepth_disable`, `scmd_timeout`, `perf_mode`, `event_log_level`, `enable_sdev_max_qd`, `poll_queues`, `host_tagset_enable`.
- `megasas_pci_table` and `megasas_set_adapter_type()` map PCI IDs to adapter families (`MFI_SERIES`, `THUNDERBOLT_SERIES`, `INVADER_SERIES`, `VENTURA_SERIES`, `AERO_SERIES`).
- Per-generation `megasas_instance_template_*` tables abstract register protocol differences: interrupt enable/disable/clear, FW status read, reset, command post, ISR/tasklet hook, init path.
- Command lifecycle centers on `megasas_get_cmd()`, `megasas_build_ldio()`, `megasas_build_dcdb()`, `megasas_build_and_issue_cmd()`, `megasas_complete_cmd()`, `megasas_return_cmd()`.
- Internal FW/DCMD paths use `megasas_issue_polled()`, `megasas_issue_blocked_cmd()`, `megasas_issue_blocked_abort_cmd()`, plus many DCMD helpers for controller/device properties, PD/LD lists, AEN, crash dump, snapdump, SR-IOV heartbeat/affiliation.
- Host integration is through `megasas_template` (`queuecommand`, timeout/reset handlers, `sdev_*`, `map_queues`, `mq_poll`, sysfs host attrs).

Dependencies/integration role:
- Heavy Linux kernel integration: PCI, DMA/coherent pools, SCSI midlayer, blk-mq queue mapping, IRQ/MSI-X, timers, workqueues, tasklets, sysfs, debugfs hooks, character device ioctls.
- Depends on types/macros/functions from `megaraid_sas.h` and `megaraid_sas_fusion.h`; Fusion-specific helpers are called but not defined here (`megasas_reset_fusion`, `megasas_ioc_init_fusion`, `megasas_release_fusion`, map sync/validation, watchdogs, abort/target-reset helpers).
- Serves as the central integration point for management interfaces: char device `megaraid_sas_ioctl`, driver attrs (`version`, `release_date`, debug/support flags), and host attrs (`fw_crash_*`, outstanding counts, queue-depth toggle, register dump, `raid_map_id`).

Risks:
- Concurrency is complex: shared state spans spinlocks, mutexes, atomics, tasklets, timers, delayed work, IRQ context, and suspend/remove/OCR paths. Lock-drop/reset/reacquire flows around DCMD timeouts are especially race-prone.
- Reset/OCR logic is sprawling and duplicated across normal timeout, FW fault ISR, suspend/resume, and SR-IOV heartbeat failure; recovery correctness depends on many flags (`adprecovery`, `issuepend_done`, `fw_reset_no_pci_access`, `DRV_DCMD_SKIP_REFIRE`).
- IOCTL path (`megasas_mgmt_fw_ioctl`) is a large privileged attack surface: it copies user-controlled frames/SGL metadata, allocates DMA buffers per SGE, and conditionally exposes NVMe/toolbox commands.
- `format_timestamp()` and `format_class()` return pointers to static buffers, so log formatting is not reentrant.
- Memory ownership is intricate: controller-global DMA buffers, per-command frame/sense DMA pools, Fusion maps, heartbeat buffers, crash buffers, VF affiliation buffers. Failure unwinding is extensive and easy to break.

Study notes:
- Read it as layered subsystems: probe/init, transport abstraction (`instancet`), I/O fast path, DCMD/control path, recovery/reset, device enumeration/AEN, userspace interfaces, then PM/remove.
- The visible ABI/control surface is substantial: sysfs attributes, ioctl command validation, AEN poll/fasync, and FW DCMD opcodes.
- Queueing model differs by family: MFI uses reply queue + producer/consumer indices; Fusion paths are mostly delegated to external helpers but still share enumeration, properties, and recovery policy here.
- Performance tuning is embedded in MSI-X allocation and queue mapping: balanced vs latency mode, poll queues, affinity hints, RDPQ, shared host tagset.

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_sas_debugfs.c`

Purpose: optional `CONFIG_DEBUG_FS` support for MegaRAID, mainly exposing a Fusion adapter’s driver RAID map via debugfs.

Important symbols/configuration:
- Global root dentry: `megasas_debugfs_root`.
- Read plumbing: `megasas_debugfs_read()` uses `simple_read_from_buffer()` on a per-open buffer descriptor.
- Open hook `megasas_debugfs_raidmap_open()` binds `fusion->ld_drv_map[instance->map_id & 1]` and `fusion->drv_map_sz` into a transient debug buffer.
- Lifecycle helpers exported to the main driver: `megasas_init_debugfs()`, `megasas_exit_debugfs()`, `megasas_setup_debugfs()`, `megasas_destroy_debugfs()`.
- Per-adapter tree is `megaraid_sas/scsi_hostN/raidmap_dump`.

Dependencies/integration role:
- Builds on debugfs plus `megaraid_sas_fusion.h`/`megaraid_sas.h` data structures.
- Only meaningful for Fusion adapters (`instance->ctrl_context` present); base driver calls setup/destroy from probe/remove and global init/exit.
- Exposes internal map memory directly from driver-owned structures rather than generating a formatted dump.

Risks:
- Visible type mismatch: `megasas_debugfs_raidmap_open()` allocates `struct megasas_debugfs_buffer`, but `megasas_debugfs_release()` declares `struct megasas_debug_buffer *debug`. If those are not aliases in headers, this is a compile-time bug.
- The file exposes raw in-memory RAID map bytes with no stability or versioning guarantee; consumers must already know the binary layout.
- Open stores a live pointer into `fusion->ld_drv_map`; readers rely on that memory remaining valid across map swaps/reset/remove.

Study notes:
- This file is intentionally thin; nearly all semantics come from the map layout maintained elsewhere.
- The debugfs API contract is “binary snapshot by pointer/length”, not a textual diagnostic interface.
- The `#else` stubs keep callers unconditional, so debugfs integration in the base driver does not need `#ifdef` guards.
