# Research: sources/bpf-next/drivers/ata/libata-core.c

Source group: `group-001043-818efe59c894`
Grouped report: `Docs/researches/groups/group-001043-818efe59c894_research.md`

## `sources/bpf-next/drivers/ata/libata-core.c`
Core libata implementation file for ATA/SATA device management. It provides the generic library layer that low-level ATA host drivers plug into: port/link/device initialization, IDENTIFY parsing, transfer-mode negotiation, internal command execution, error-handling hooks, power management, host registration, and quirk handling. It exports many symbols used across libata LLDDs and the SCSI translation layer.

- Important symbols and configuration:
  - `ata_base_port_ops` defines the default reset/EH callbacks (`ata_std_prereset`, `ata_std_postreset`, `ata_std_error_handler`, `ata_std_sched_eh`, `ata_std_end_eh`).
  - Module params gate behavior globally: `atapi_enabled`, `atapi_dmadir`, `atapi_passthru16`, `libata_fua`, `ata_ignore_hpa`, `libata_dma_mask`, `ata_probe_timeout`, `libata_noacpi`, `libata_allow_tpm`, `atapi_an`.
  - `CONFIG_ATA_FORCE` adds `libata.force` parsing via `ata_force_tbl`, allowing overrides for cable type, link speed, xfer mode, quirks, flags, and per-device quirk values.
  - Transfer helpers: `ata_pack_xfermask`, `ata_unpack_xfermask`, `ata_xfer_mask2mode`, `ata_xfer_mode2mask`, `ata_mode_string`.
  - Core request builders: `ata_build_rw_tf`, `ata_set_rwcmd_protocol`, `ata_tf_read_block`.
  - Internal command path: `ata_exec_internal`, `ata_qc_issue`, `ata_qc_complete`, `__ata_qc_complete`, DMA SG helpers.
  - Device lifecycle/config: `ata_dev_read_id`, `ata_dev_configure`, `ata_dev_revalidate`, `ata_set_mode`, `ata_dev_set_feature`, `ata_hpa_resize`.
  - Host/port lifecycle: `ata_port_alloc/free`, `ata_host_alloc`, `ata_host_start`, `ata_host_register`, `ata_host_activate`, `ata_host_detach`.

- Dependencies and integration role:
  - Depends heavily on kernel core APIs (`spinlock`, `workqueue`, `completion`, `timer`, `devres`, `kref`, PM, PCI/platform APIs), SCSI midlayer headers, and libata internal headers (`linux/libata.h`, `"libata.h"`, `"libata-transport.h"`).
  - Integrates ATA devices into Linux through SCSI host registration (`ata_scsi_add_hosts`, `ata_scsi_scan_host`) and transport objects (`ata_tport_add`, `ata_tlink_delete`).
  - Delegates hardware-specific operations through `ata_port_operations` callbacks such as `qc_issue`, `qc_prep`, `set_piomode`, `set_dmamode`, `port_start/stop`, `read_id`, `mode_filter`, `post_internal_cmd`.
  - Uses SATA SCR accessors, ACPI hooks, tracepoints, LED triggers, and runtime/system PM entry points.

- Key behaviors to study:
  - IDENTIFY/configure flow: `ata_dev_read_id()` -> `ata_dev_configure()` -> `ata_set_mode()`.
  - Error and completion model: internal vs non-internal queued commands, EH ownership, `ATA_QCFLAG_EH`, revalidation scheduling, timeout freezing.
  - Addressing/mode selection: NCQ vs LBA48 vs LBA28 vs CHS in `ata_build_rw_tf()`.
  - Capability logs: READ LOG EXT path (`ata_read_log_page`) feeds NCQ send/recv, NCQ priority, ZAC, trusted computing, CDL, CPR, DevSleep, log directory caching.
  - Quirk plumbing: static glob-based device tables plus `libata.force` overrides; some quirks also carry values (`ATA_QUIRK_MAX_SEC`).

- Risks and tricky areas:
  - Concurrency is subtle: many paths require host lock or EH ownership; `ata_exec_internal()` temporarily preempts active-tag state and races with IRQ completion.
  - Device state may change during revalidation/HPA unlock; `ata_dev_revalidate()` has special-case recovery for late HPA lock/unlock.
  - Quirk tables materially change behavior and are model/revision-string dependent; bad matches or stale entries can affect DMA, NCQ, FUA, LPM, TRIM, max sectors, or device enablement.
  - Transfer-mode selection combines controller masks, cable detection, device IDENTIFY data, simplex constraints, and optional LLDD filtering; regression risk is high.
  - PM/runtime PM and detach paths rely on EH synchronization and deferred work cancellation; ordering bugs could leave devices busy or detached incompletely.

- Study notes:
  - This file is the policy-heavy center of libata, not just helpers. LLDDs mainly provide hardware operations; this file decides most probing/configuration/error semantics.
  - The exported helpers are ABI-like within the kernel, but the file header explicitly warns against assuming stable libata internal API/ABI.
  - For understanding behavior, trace around these clusters: device iteration (`ata_link_next`, `ata_dev_next`), command submission/completion, IDENTIFY parsing, quirk resolution, and host registration/probe.
