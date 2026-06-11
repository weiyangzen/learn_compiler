# Research: sources/bpf-next/drivers/scsi/bfa/bfad.c

Source group: `group-003187-b26b6c8d5757`
Grouped report: `Docs/researches/groups/group-003187-b26b6c8d5757_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfad.c`
- Purpose: Linux PCI driver entrypoint and lifecycle manager for the BR-series adapter. It handles module parameters, firmware loading, PCI/MSI-X setup, HAL memory allocation, BFA/FCS attach/start/stop, and PCI error recovery.
- Important symbols/configuration:
  - Global module params expose queue/resource sizing and behavior knobs: `num_rports`, `num_ios`, `num_fcxps`, `num_ufbufs`, `num_sgpgs`, `reqq_size`, `rspq_size`, `rport_del_timeout`, `bfa_linkup_delay`, `fdmi_enable`, `pcie_max_read_reqsz`, `max_rport_logins`, etc.
  - Firmware filenames are fixed by ASIC family: `BFAD_FW_FILE_CB`, `BFAD_FW_FILE_CT`, `BFAD_FW_FILE_CT2`.
  - `bfad_sm_*` is the driver-instance FSM spanning probe/init/operational/stop/failure.
  - `bfad_hal_mem_alloc()` and `bfad_hal_mem_release()` materialize the memory plan produced by `bfa_cfg_get_meminfo()`.
  - Interrupt flow is split between line-based `bfad_intx()` and MSI-X `bfad_msix()`, with `bfad_setup_intr()` deciding the path.
  - PCI error recovery is explicitly wired through `bfad_pci_error_detected`, `bfad_pci_slot_reset`, `bfad_pci_mmio_enabled`, and `bfad_pci_resume`.
- Dependencies: standard Linux PCI, firmware, timer, IRQ, workqueue, completion, and kthread APIs; BFA core (`bfa_attach`, `bfa_iocfc_*`), FCS (`bfa_fcs_*`), and IM/SCSI glue (`bfad_im_*`).
- Integration role: this file is the kernel-facing shell around the service/HAL code. It converts Linux probe/remove/error-recovery events into BFA attach/init/start/stop flows and provides the policy/config layer above the generic BFA services.
- Risks visible in code:
  - `bfad_read_firmware()` calls `release_firmware(fw)` even when `request_firmware()` failed, leaving `fw` potentially uninitialized.
  - The init path is subtle: a dormant kthread created in `bfad_sm_uninit()` is later used as a delayed “HAL init success” notifier after `bfa_cb_init()`. That coupling is easy to break when changing startup sequencing.
  - Firmware images are cached in global module-scope pointers/sizes, so lifetime is module-wide rather than device-wide.
  - Interrupt setup/fallback has multiple branches (full MSI-X, 1-vector retry on CT, INTx fallback), which complicates cleanup symmetry.
- Study notes: best entry sequence is `bfad_pci_probe()` -> `bfad_drv_init()` -> `bfa_sm_send_event(...BFAD_E_CREATE)` -> `bfad_sm_created()`/`bfad_sm_initializing()` -> `bfad_start_ops()`. For teardown, follow `bfad_pci_remove()` and the PCI error handlers in parallel.
