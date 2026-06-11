# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc.h

Source group: `group-003219-f24d7c81355f`
Grouped report: `Docs/researches/groups/group-003219-f24d7c81355f_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc.h`
Purpose: primary internal header for the `lpfc` Fibre Channel HBA driver. It defines driver-wide constants, protocol/state enums, DMA/container types, vport/HBA core structs, feature flags, and many inline helpers.

Important symbols/configuration:
- Revision/device constants: `LPFC_SLI_REV{2,3,4}`, PCI device group flags, queue/depth/link-speed limits.
- DMA/container types: `lpfc_dmabuf`, `lpfc_dma_pool`, `hbq_dmabuf`, `rqb_dmabuf`, mailbox extension context, expedite pool, RAS logging buffers.
- Firmware/feature/VPD structures:
  - `lpfc_vpd_t` with endian-sensitive bitfields for SLI3 feature capabilities.
  - congestion-management structs `lpfc_cgn_param`, `lpfc_cgn_info`, `lpfc_cgn_stat`, `lpfc_cgn_acqe_stat`.
  - VMID-related types `lpfc_vmid`, `lpfc_vmid_context`, priority-range metadata.
- State enums:
  - discovery and HBA lifecycle: `enum discovery_state`, `enum hba_state`.
  - generic flags: `enum lpfc_hba_flag`, `enum lpfc_fc_flag`, `enum lpfc_load_flag`, `enum lpfc_hba_bit_flags`.
  - interrupt/channel/temperature/ras helper enums.
- Core objects:
  - `struct lpfc_vport`: per-port discovery/session state, timers, work flags, VMID settings, FDMI masks, NVMe localport.
  - `struct lpfc_hba`: enormous per-adapter state block with function-pointer jump tables for SCSI/IOCB/MBOX/SLI ops, queues, timers, memory pools, PCI BAR mappings, config tunables, stats, debugfs state, CMF/congestion state, and port lists.
- Inline helpers:
  - `lpfc_shost_from_vport()`, `lpfc_set_loopback_flag()`, `lpfc_is_link_up()`, `lpfc_worker_wake_up()`.
  - MMIO wrappers `lpfc_readl()` and `lpfc_sli_read_hs()`.
  - ring/CPU helpers `lpfc_phba_elsring()`, `lpfc_next_online_cpu()`, `lpfc_next_present_cpu()`.
  - `lpfc_sli4_mod_hba_eq_delay()` writes SLI4 EQ delay register.
  - `DECLARE_ENUM2STR_LOOKUP(...)` macro for enum-to-string tables.
  - VMID feature gate `lpfc_is_vmid_enabled()`.
  - accessor shims `get_job_*()` that abstract SLI3 vs SLI4 field layout for IOCB/WQE completion parsing.

Dependencies:
- SCSI host layer, workqueues, timers, hash tables, PCI/MMIO helpers, NVMe FC target/local-port types, many driver-private structs declared elsewhere.
- Significant ABI coupling to hardware/firmware layouts through packed/leXX fields, bitfields, BAR offsets, and queue register formats.

Integration role:
- This header is the structural backbone of the driver. It centralizes both software architecture and hardware-facing layout/flag contracts used across the whole `lpfc-objs` set.

Risks:
- `struct lpfc_hba` is very large and multiplexes many responsibilities; changes can ripple broadly and silently.
- Multiple unions/bitfields/endian-conditional layouts and SLI3/SLI4 dual-path accessors are easy places for subtle compatibility bugs.
- Inline MMIO helpers encode hardware error assumptions such as `0xffffffff` meaning failure.
- Comments explicitly warn that some structure alignment must match firmware; any field edits are ABI-sensitive.

Study notes:
- Treat this header as the driver’s control-plane schema.
- The function-pointer tables near the top of `struct lpfc_hba` are key to understanding how the same driver supports different SLI generations and modes without pervasive `if` ladders.
- The `get_job_*()` helpers are a compact example of that abstraction strategy.
