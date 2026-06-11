## `sources/bpf-next/drivers/scsi/megaraid.h`
- Purpose: legacy MegaRAID mailbox-driver header for `drivers/scsi/megaraid.c` style code. It defines firmware mailbox layouts, passthrough packets, ioctl ABI, RAID inquiry/config structures, controller soft state, and internal function prototypes.
- Important symbols/config: feature toggles like `MEGA_HAVE_CLUSTERING`, `MEGA_HAVE_ENH_PROC`, queue sizing (`MAX_COMMANDS`, `DEF_CMD_PER_LUN`, `MAX_SGLIST`), on-wire mailbox structs `mbox_t`/`mbox64_t`, passthrough structs `mega_passthru` and `mega_ext_passthru`, per-command `scb_t`, adapter state `adapter_t`, ioctl packets `uioctl_t` and `nitioctl_t`, and many firmware opcodes such as `MEGA_MBOXCMD_*`, `FC_NEW_CONFIG`, `FC_DEL_LOGDRV`, `MEGA_CLUSTER_CMD`.
- Dependencies: Linux SCSI core (`struct scsi_cmnd`, `Scsi_Host`), PCI/MMIO/port I/O, DMA mapping, procfs, synchronization (`spinlock_t`, `mutex`, `completion`, atomics), plus user ABI details via `__user` pointers and `BITS_PER_LONG`.
- Integration role: this file is the contract layer between the kernel driver, MegaRAID firmware mailbox protocol, proc/ioctl user interfaces, and the mid-layer SCSI queue/reset hooks declared at the end.
- Risks: extensive `__attribute__((packed))` and bitfields make layout/compiler assumptions critical; duplicated protocol constants vs the newer `drivers/scsi/megaraid/*` subtree can drift; ioctl structs embed raw userspace pointers with 32/64-bit conditional layout, so compat behavior is fragile; firmware-facing numeric limits are hard-coded and tightly coupled to old hardware generations.
- Study notes: treat this as the old-driver ABI map. The most useful anchors are `scb_t`, `adapter_t`, `uioctl_t`/`nitioctl_t`, and the mailbox command constant block.

## `sources/bpf-next/drivers/scsi/megaraid/Makefile`
- Purpose: Kbuild entry for the MegaRAID driver family under `drivers/scsi/megaraid/`.
- Important symbols/config: `CONFIG_MEGARAID_MM` builds `megaraid_mm.o`; `CONFIG_MEGARAID_MAILBOX` builds `megaraid_mbox.o`; `CONFIG_MEGARAID_SAS` builds `megaraid_sas.o` from `megaraid_sas_base.o`, `megaraid_sas_fusion.o`, `megaraid_sas_fp.o`, and `megaraid_sas_debugfs.o`.
- Dependencies: pure Kbuild wiring; selected objects depend on matching Kconfig symbols not shown here.
- Integration role: shows this subtree contains a shared management module (`megaraid_mm`) reused by at least the mailbox driver and likely other MegaRAID variants.
- Risks: the management module is optional at build time; consumers must ensure symbol/export dependencies line up across configs.
- Study notes: this file is the quickest proof that `megaraid_mm.c` is intended as reusable infrastructure, not mailbox-only logic.

## `sources/bpf-next/drivers/scsi/megaraid/mbox_defs.h`
- Purpose: mailbox-protocol definition header for the unified MegaRAID mailbox driver stack.
- Important symbols/config: firmware opcodes (`MBOXCMD_*`, `FC_NEW_CONFIG`, `SUPPORT_EXT_CDB`, clustering and BIOS commands), state enums (`PDRV_*`, `RDRV_*`), geometry/limits (`MAX_LOGICAL_DRIVES_*`, `MBOX_MAX_PHYSICAL_DRIVES`, span depths), and packed firmware data structures such as `mbox_t`, `mbox64_t`, `mraid_passthru_t`, `mraid_epassthru_t`, inquiry/product/config structs, disk array layouts, and SG formats `mbox_sgl32`/`mbox_sgl64`.
- Dependencies: only `linux/types.h`; this is intentionally a low-level protocol/layout header.
- Integration role: shared binary contract used by both the mailbox transport (`megaraid_mbox.c/.h`) and management/ioctl code (`megaraid_ioctl.h`, `megaraid_mm.h`), replacing many definitions that also exist in the older top-level `megaraid.h`.
- Risks: protocol duplication with the old header can diverge; bitfield-packed structs remain ABI-sensitive; comments note some undocumented semantics such as `cd_rom`, so some fields are carried forward without clear behavioral documentation.
- Study notes: use this file as the authoritative on-wire layout reference for the newer mailbox subtree. The best entry points are `mbox_t`, `mraid_passthru_t`, `mraid_inquiry3_t`, and `struct private_bios_data`.

## `sources/bpf-next/drivers/scsi/megaraid/mega_common.h`
- Purpose: common internal header shared by low-level MegaRAID drivers, abstracting generic SCB handling and adapter state outside a specific transport.
- Important symbols/config: generic `scb_t`, generic `adapter_t`, SCB state bits, DMA-type flags, device-map helpers/macros (`MRAID_GET_DEVICE_MAP`, `MRAID_IS_LOGICAL`), host/scsi conversion macros, debug/assert helpers, and `struct mraid_pci_blk` for DMA block bookkeeping.
- Dependencies: broad kernel/SCSI include set, DMA APIs, PCI, interrupts, block layer, lists, module params.
- Integration role: provides the base control-plane model that `megaraid_mbox.c` fills in with mailbox-specific `raid_device` and `ccb` data. It also defines the shared adapter fields consumed by the management module.
- Risks: macro-heavy device mapping hides control flow and depends on `adapter->device_ids` being initialized consistently; the generic `adapter_t` name collides conceptually with the separate legacy `adapter_t` in top-level `megaraid.h`; comments mention cache-placement intent, so field reordering is nontrivial.
- Study notes: start here to understand the common runtime model: `adapter_t` owns pools/lists/timeouts, `scb_t` is the per-command carrier, and mailbox-specific code hangs off `ccb` plus `raid_device`.

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_ioctl.h`
- Purpose: shared ioctl/management ABI header between user space, the common management module, and low-level MegaRAID drivers.
- Important symbols/config: logging levels and `con_log`, ioctl command namespace (`MEGAIOC_MAGIC`, `MEGAIOCCMD`, `USCSICMD`, `GET_*` opcodes), packet formats `uioc_t`, `mraid_hba_info_t`, `mcontroller_t`, DMA-pool descriptor `mm_dmapool_t`, and registration object `mraid_mmadp_t`.
- Dependencies: kernel types, timers/semaphores, list handling, DMA pool support, and mailbox protocol types from `mbox_defs.h`.
- Integration role: `uioc_t` is the normalized kernel-internal management packet understood by low-level drivers; `mraid_mmadp_t` is the registration contract used by `megaraid_mm.c` to expose a char-device ioctl path to specific adapters.
- Risks: `uioc_t` is dual-purpose, mixing user ABI fields and driver-private state in one packed/aligned object; callbacks and DMA buffers are embedded into the same struct, so lifecycle discipline matters; old/new ioctl formats coexist, increasing compatibility complexity.
- Study notes: focus on `uioc_t` and `mraid_mmadp_t`. They explain nearly all interactions between `megaraid_mm.c` and `megaraid_mbox.c`.

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_mbox.c`
- Purpose: mailbox-based MegaRAID low-level driver. It probes PCI HBAs, initializes firmware mailbox transport, translates SCSI commands into mailbox/passthrough requests, handles interrupts/completions, exposes sysfs attributes, and integrates with the common management module.
- Important symbols/config: module params `unconf_disks`, `busy_wait`, `max_sectors`, `cmd_per_lun`, `fast_load`, `debug_level`; PCI match table `pci_id_table_g`; SCSI host template `megaraid_template_g`; init/probe/remove/shutdown path; mailbox issuance helpers (`mbox_post_cmd`, `mbox_post_sync_cmd`, `megaraid_busywait_mbox`); command builder `megaraid_mbox_build_cmd`; ISR/DPC pair `megaraid_isr` and `megaraid_mbox_dpc`; management entrypoints `megaraid_mbox_mm_handler` and sysfs LD-map fetch path.
- Dependencies: mailbox protocol/types from `megaraid_mbox.h`, common adapter/SCB machinery, PCI/DMA APIs, SCSI mid-layer, tasklets, wait queues/timers, sysfs attributes, and exported management-module symbols.
- Integration role: this is the concrete transport implementation for `CONFIG_MEGARAID_MAILBOX`. It consumes the common adapter model from `mega_common.h`, registers itself with the SCSI core, and delegates user-management command multiplexing to `megaraid_mm.c`.
- Risks: heavy reliance on old mailbox polling/doorbell sequencing and magic status values makes timeout behavior delicate; completion and reset paths coordinate multiple lists plus tasklet context, so ordering bugs would be hard to debug; `wait_till_fw_empty` manipulates `adapter->quiescent` as a counter while most code treats it as boolean; synchronous firmware commands and sysfs management paths share controller resources and can stall on firmware nonresponse.
- Study notes: trace the main data path in this order: `megaraid_probe_one` -> `megaraid_init_mbox` -> `megaraid_queue_command_lck` -> `megaraid_mbox_build_cmd` -> `mbox_post_cmd` -> `megaraid_ack_sequence` -> `megaraid_mbox_dpc`. For management traffic, trace `megaraid_cmm_register` -> `megaraid_mbox_mm_handler`.

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_mbox.h`
- Purpose: mailbox-driver-private header that binds the generic MegaRAID common layer to mailbox-specific transport structures and constants.
- Important symbols/config: version strings, supported PCI IDs/subsystem IDs, mailbox tuning constants (`MBOX_MAX_SCSI_CMDS`, `MBOX_MAX_USER_CMDS`, `MBOX_MAX_SG_SIZE`, timeout/reset values), mailbox command-control block `mbox_ccb_t`, mailbox-device soft state `mraid_device_t`, and MMIO/doorbell macros `RDINDOOR`, `WRINDOOR`, `RDOUTDOOR`, `WROUTDOOR`.
- Dependencies: `mega_common.h`, `mbox_defs.h`, `megaraid_ioctl.h`, DMA pools, wait queues, mutexes, MMIO accessors.
- Integration role: this header is the transport glue for `megaraid_mbox.c`; `adapter_t::raid_device` points at `mraid_device_t`, and each generic `scb_t` carries a mailbox-specific `mbox_ccb_t`.
- Risks: many fixed-size arrays are sized to controller maxima and baked into `mraid_device_t`; MMIO register offsets are hard-coded; naming overlaps with the legacy driver header (`_MEGARAID_H_`) could be confusing when both implementations are studied together.
- Study notes: `mraid_device_t` is the mailbox-driver equivalent of a per-adapter hardware context. `mbox_ccb_t` is the per-command transport payload holder.

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_mm.c`
- Purpose: common management module exposing a misc char device (`megadev0`) and translating user ioctls into normalized management packets for registered low-level MegaRAID drivers.
- Important symbols/config: global mutex `mraid_mm_mutex`, miscdevice `megaraid_mm_dev`, adapter registry (`adapters_list_g`, `adapters_count_g`), old-to-new ioctl conversion (`mimd_to_kioc`, `kioc_to_mimd`), DMA-buffer attachment, kioc pool management, timeout handling (`lld_timedout`), exported registration APIs `mraid_mm_register_adp`, `mraid_mm_unregister_adp`, `mraid_mm_adapter_app_handle`.
- Dependencies: `megaraid_mm.h` and thus `megaraid_ioctl.h`/`mbox_defs.h`, miscdevice layer, DMA pools, wait queues/timers, usercopy, and low-level-driver callback `issue_uioc`.
- Integration role: decouples user ABI handling from transport drivers. Registered LLDs supply an adapter descriptor and a callback; this module owns ioctl serialization, per-adapter kioc/mailbox/passthru pools, legacy MIMD compatibility, and timeout/offline policy.
- Risks: only legacy ioctl packets are accepted even though `uioc_t` support scaffolding exists; adapter lookup is positional in a global list, so application handles depend on registration order; timeout logic sets `adp->quiescent = 0` to offline the controller, which is semantically inverted from the name and easy to misuse; old ioctl conversion forbids ext passthru from userspace, limiting capability.
- Study notes: understand this file as a broker. The key flow is `mraid_mm_ioctl` -> `mimd_to_kioc` -> `lld_ioctl` -> LLD callback -> `ioctl_done` -> `kioc_to_mimd`.

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_mm.h`
- Purpose: header for the common management module, mainly defining the deprecated legacy ioctl packet `mimd_t` and module version/debug constants.
- Important symbols/config: `LSI_COMMON_MOD_VERSION`, `LSI_DBGLVL`, `MRAID_MM_INIT_BUFF_SIZE`, and `mimd_t` with 32/64-bit conditional user-pointer layout plus embedded mailbox/passthru payload.
- Dependencies: core kernel headers, usercopy, miscdevice/module infrastructure, and mailbox/ioctl shared headers.
- Integration role: provides the userspace compatibility packet consumed by `megaraid_mm.c` for old MegaRAID applications, then translated into `uioc_t`.
- Risks: `mimd_t` is packed, pointer-size-conditional, and explicitly deprecated; any compat or alignment mistake directly affects ioctl ABI stability.
- Study notes: this file is small but important if tracing old application compatibility. `mimd_t` maps almost one-for-one to the legacy ioctl structures seen in the older top-level `megaraid.h`.
