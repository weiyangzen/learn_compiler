# Research: sources/bpf-next/drivers/scsi/ipr.h

Source group: `group-003211-c7925a995739`
Grouped report: `Docs/researches/groups/group-003211-c7925a995739_research.md`

## `sources/bpf-next/drivers/scsi/ipr.h`

Purpose: master ABI/header for the IBM Power Linux RAID `ipr` SCSI driver. It defines the hardware-facing protocol surface: adapter opcodes, IOASC status codes, timeout policy, DMA descriptor layouts, inquiry/VPD/config tables, host resource control blocks (HCAM/hostrcb), dump formats, controller/resource state objects, and helper macros/inlines used by the implementation.

Important symbols/configuration:
- Driver identity and limits: `IPR_DRIVER_VERSION`, `IPR_MAX_CMD_PER_LUN`, `IPR_NUM_INTERNAL_CMD_BLKS`, `IPR_MAX_*` device/LUN/queue/scatter-gather constants.
- Hardware IDs and feature flags: many `PCI_DEVICE_ID_*`, `IPR_SUBS_DEV_ID_*`, `IPR_USE_LONG_TRANSOP_TIMEOUT`, `IPR_USE_PCI_WARM_RESET`.
- Adapter protocol: command opcodes like `IPR_QUERY_IOA_CONFIG`, `IPR_RESET_DEVICE`, `IPR_HOST_CONTROLLED_ASYNC`, plus service action `IPR_IOA_SA_CHANGE_CACHE_PARAMS`.
- Error/status encoding: `IPR_IOASC_*` constants and decode helpers such as `IPR_IOASC_SENSE_KEY`, `IPR_IOASC_SENSE_CODE`, `IPR_IOASC_SENSE_STATUS`.
- Timeout macros depend on external runtime state such as `ipr_fastfail`, so timing behavior is partly compile-time and partly global-policy-driven.
- Compile-time feature toggles: `CONFIG_SCSI_IPR_TRACE` and `CONFIG_SCSI_IPR_DUMP` gate sysfs binary file helpers.

Key data structures:
- Wire-format/device-identification structs are tightly packed and alignment-controlled: `ipr_res_addr`, `ipr_std_inq_data`, `ipr_vpd`, `ipr_ext_vpd`, `ipr_config_table[_entry][64]`, `ipr_supported_device`.
- I/O submission/completion ABI: `ipr_cmd_pkt`, `ipr_ioadl_desc`, `ipr_ioadl64_desc`, `ipr_ioarcb`, `ipr_ioasa`, `ipr_ioasa64`, `ipr_auto_sense`.
- Async/event logging: `ipr_hcam`, `ipr_hostrcb`, and the many `ipr_hostrcb_type_*_error` overlays encode multiple firmware notification payload variants.
- Driver runtime state: `ipr_resource_entry` models discovered devices; `ipr_hrr_queue` models host response rings; `ipr_ioa_cfg` is the per-controller core object; `ipr_cmnd` is the per-command tracking object.
- Dump/firmware-update support: `ipr_sdt*`, `ipr_dump*`, `ipr_ucode_image_header`, `ipr_software_inq_lid_info`.

Dependencies:
- Linux kernel infrastructure: types/endian/unaligned access, completions, krefs, lists, irq polling, timers, workqueues, DMA pools, MMIO, PCI.
- SCSI midlayer types: `struct Scsi_Host`, `struct scsi_device`, `struct scsi_cmnd`, `struct scsi_lun`, `TYPE_DISK`, `TYPE_ENCLOSURE`, `SCSI_SENSE_BUFFERSIZE`.
- Relies on external implementation symbols/macros not defined here, notably `ipr_debug`, `ipr_fastfail`, and `ipr_format_res_path`.

Integration role:
- This header is the contract between the driver C files and the adapter firmware/register model. The packed structs and endian-tagged fields imply direct DMA/MMIO consumption by hardware/firmware, not just internal bookkeeping.
- `ipr_ioa_cfg` aggregates practically all controller subsystems: resource discovery, request pools, interrupts, dump capture, reset flow, VPD/mode page buffers, MSI-X vector descriptions, and SCSI host linkage.
- The inline type predicates (`ipr_is_ioa_resource`, `ipr_is_af_dasd_device`, `ipr_is_scsi_disk`, `ipr_is_device`, `ipr_sdt_is_fmt2`) centralize classification logic that likely drives error handling, scanning, and queueing policy.

Risks / sharp edges:
- Heavy use of `__attribute__((packed, aligned(...)))`, mixed 32/64-bit unions, and explicit big-endian fields means ABI breakage or subtle corruption is easy if layouts are changed.
- Many lengths/counts are macro-derived from runtime fields (`ioa_cfg->max_cmds`) or hardware format (`PAGE_SIZE`, SIS32 vs SIS64); allocation/iteration code must match exactly.
- Logging and identification macros branch on SIS32/SIS64 format differences; incorrect format assumptions would misparse addresses/resource paths.
- `writeq` fallback writes high then low 32 bits; callers must match hardware ordering expectations.
- Bitfield-heavy state in `ipr_ioa_cfg` and `ipr_resource_entry` packs many driver modes into small flags, which can complicate concurrency reasoning.

Study notes:
- Read this file in layers: constants/opcodes -> DMA request/response structs -> hostrcb/error overlays -> runtime controller objects.
- Pay special attention to SIS32 vs SIS64 duplication patterns (`*_64` structs, `res_path` vs `res_addr`, 32-bit vs 64-bit DMA address fields); that split appears fundamental to the driver design.
- `ipr_ioa_cfg` is the best anchor for understanding subsystem boundaries, while `ipr_cmnd` shows the full lifecycle payload for a single command.
