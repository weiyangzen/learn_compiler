## `sources/bpf-next/drivers/scsi/lpfc/lpfc_attr.c`

- **Purpose:** Central sysfs/module-parameter plumbing for the `lpfc` Fibre Channel HBA driver. It exposes adapter and vport configuration, live status, statistics, reset/control entry points, FC transport callbacks, and binary sysfs accessors (`ctlreg`, deprecated `mbox`).

- **Important symbols and structure:** The file is dominated by `*_show`/`*_store` sysfs handlers, helper routines for reset/offline flows (`lpfc_issue_lip`, `lpfc_do_offline`, `lpfc_selective_reset`, `lpfc_reset_pci_bus`, `lpfc_sli4_pdev_reg_request`), resource/stat readers (`lpfc_get_hba_info`, `lpfc_get_stats`, `lpfc_reset_stats`), and transport glue (`lpfc_transport_functions`, `lpfc_vport_transport_functions`). Large macro families such as `lpfc_param_show/init/set/store` and `lpfc_vport_param_*` generate repetitive config handlers, while `DEVICE_ATTR*` declarations and `lpfc_hba_attrs` / `lpfc_vport_attrs` define the exported ABI surface.

- **Configuration surface:** This file implements both module parameters and matching sysfs attributes for a large set of tunables: topology, link speed, queue depths, polling, MSI/MSI-X, NVMe/FCP enablement, SR-IOV VF count, firmware upgrade trigger, congestion management, VMID, BlockGuard, OAS/“XLane”, RAS firmware logging, BB credit recovery, interrupt/EQ/CQ tuning, discovery timeouts, and reset permissions. `lpfc_get_cfgparam()` and `lpfc_get_vport_cfgparam()` materialize those globals into `phba->cfg_*` / `vport->cfg_*` fields at probe/create time, including inter-parameter dependency adjustment in `lpfc_nvme_mod_param_dep()`.

- **Dependencies visible here:** Heavy coupling to Linux kernel subsystems: SCSI host/target/FC transport APIs, PCI/AER/SR-IOV, workqueues/completions/spinlocks, per-CPU stats, timers, atomic counters, sysfs/device attributes, and NVMe/FC transport. It also depends on many `lpfc_*` internal types/functions/macros declared in headers such as `lpfc_hw4.h`, `lpfc_sli4.h`, `lpfc_nvme.h`, `lpfc_scsi.h`, and `lpfc_attr.h`; much behavior is delegated through function pointers or mailbox helpers rather than implemented locally.

- **Integration role:** This is the operator-facing control plane for the driver. User space reaches the driver through sysfs/module parameters; the FC transport reaches it through `fc_function_template`; internal driver init paths call into this file to validate defaults; and runtime health/reset/debug workflows rely on the reset, statistics, and register-access helpers here.

- **Risks and sharp edges:** Many stores trigger disruptive side effects immediately (`link_state`, `board_mode`, topology/link speed changes, SR-IOV toggles, firmware dump/reset, PCI bus reset). Concurrency is nontrivial: handlers mix locks, workqueue events, per-CPU counters, and mailbox waits. Several info paths manually build `PAGE_SIZE` buffers with repeated `strlcat`/`scnprintf`; there is explicit overflow detection, which suggests this area is brittle. `sysfs_ctlreg_write()` permits direct register writes when offline and guarded only by the `"EMLX"` key, making it an intentionally dangerous debug ABI. Some interfaces preserve backward compatibility but are effectively no-ops or deprecated (`mbox`, AER enable store).

- **Study notes:** Read this file in layers: first the macro families in the middle, then the `DEVICE_ATTR*` declarations and attribute arrays to understand the exported ABI, then `lpfc_get_cfgparam()` / `lpfc_get_vport_cfgparam()` to see which globals actually matter at runtime. For behavior, the most consequential paths are reset/offline, link/topology/link-speed setters, NVMe info/stat reporting, OAS/XLane state handling, and FC transport callbacks.

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_attr.h`

- **Purpose:** Small macro header that defines the code-generation pattern for `lpfc` module parameters and sysfs attributes. It abstracts common combinations of module parameter declaration, description, init/show/set/store helpers, and `DEVICE_ATTR` registration.

- **Important symbols:** `LPFC_ATTR`, `LPFC_ATTR_R`, `LPFC_ATTR_RW`, `LPFC_BBCR_ATTR_RW`, `LPFC_ATTR_HEX_R/RW`, and the parallel `LPFC_VPORT_*` forms. These macros expand into `static uint lpfc_<name>`, `module_param(...)`, `MODULE_PARM_DESC(...)`, and calls to the helper macros defined in `lpfc_attr.c` such as `lpfc_param_init`, `lpfc_param_show`, `lpfc_param_store`, `lpfc_vport_param_set`, etc.

- **Dependencies visible here:** This header assumes the including translation unit already defines the helper macro families (`lpfc_param_*`, `lpfc_vport_param_*`) and has access to kernel macros like `module_param`, `MODULE_PARM_DESC`, `DEVICE_ATTR`, `S_IRUGO`, and `S_IWUSR`. It is therefore tightly bound to `lpfc_attr.c` rather than standalone.

- **Integration role:** It is the declarative layer for the driver’s configuration ABI. In `lpfc_attr.c`, nearly all parameter declarations use these macros, so this header effectively standardizes how user-visible tunables are surfaced and validated.

- **Risks and sharp edges:** Because these are textual macros, their behavior is only as correct as the helper macros they invoke; subtle differences in permissions and generated functions are easy to miss during review. The macros also hard-code legacy permission constants (`S_IRUGO`) and generate storage symbols in the global namespace (`lpfc_<name>`), so naming collisions and refactoring friction are real concerns.

- **Study notes:** Treat this file as the schema for the rest of `lpfc_attr.c`. To understand any `LPFC_ATTR*` call in the C file, expand it mentally into four pieces: module parameter storage, module parameter metadata, init/show/set/store helpers, and the actual sysfs attribute object.
