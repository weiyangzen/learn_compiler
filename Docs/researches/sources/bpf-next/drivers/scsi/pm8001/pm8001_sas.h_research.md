# Research: sources/bpf-next/drivers/scsi/pm8001/pm8001_sas.h

Source group: `group-003251-955e92ccd80a`
Grouped report: `Docs/researches/groups/group-003251-955e92ccd80a_research.md`

## `sources/bpf-next/drivers/scsi/pm8001/pm8001_sas.h`

Purpose: primary public header for the driver. It defines driver-wide constants, logging macros, controller dispatch ABI, HBA/PHY/port/device/CCB state structs, firmware-facing memory/queue/config table layouts, and inline CCB allocation/free helpers used by the runtime path.

Important symbols/configuration:
- Driver identity/logging: `DRV_NAME`, `DRV_VERSION`, `PM8001_*_LOGGING` bitmask flags, `pm8001_info`, `pm8001_dbg`.
- Dispatch ABI: `struct pm8001_dispatch` is the core hardware abstraction layer. Every chip-specific implementation must provide init/reset/IRQ/request/NVMD/device/PHY/error hooks matching this interface.
- Topology/runtime state: `struct pm8001_hba_info`, `pm8001_phy`, `pm8001_port`, `pm8001_device`, `pm8001_ccb_info`.
- Firmware/DMA structures: `pm8001_prd`, `mpi_mem`, `mpi_mem_req`, `inbound_queue_table`, `outbound_queue_table`, `main_cfg_table`, `general_status_table`, `fw_control_info`, `fw_control_ex`, `pm8001_fw_image_header`.
- Device-state constants: `DS_OPERATIONAL`, `DS_PORT_IN_RESET`, `DS_IN_RECOVERY`, `DS_IN_ERROR`, `DS_NON_OPERATIONAL`.
- Inline tag/CCB helpers: `pm8001_ccb_alloc()`, `pm8001_ccb_free()`, `pm8001_ccb_task_free_done()` tie block-layer request tags and reserved tags into a unified `ccb_info[]` array.

Dependencies:
- Pulls in kernel, PCI, DMA, IRQ, workqueue, blk-mq, libsas, libata, and driver-local `pm8001_defs.h`.
- Exposes external symbols from other compilation units: dispatch tables, sysfs attribute groups, thermal/fatal-dump helpers, MPI helpers, PHY-profile setters.

Integration role:
- Defines the internal ABI shared across init, SAS runtime, chip-specific transport code, firmware/IOCTL code, and sysfs/control paths.
- The `pm8001_hba_info` layout is the canonical state object threaded through nearly every callback and IRQ path.
- `struct pm8001_dispatch` is the clearest contract boundary between generic driver logic and chip-family-specific hardware programming.

Risks:
- Many firmware-visible structures use packed/raw integer layouts and magic offsets; ABI mistakes here would be silent and severe.
- `pm8001_ccb_free()` always calls `pm8001_tag_free()`, but `pm8001_tag_free()` only clears bitmap-managed reserved tags; higher tags rely on external request-tag lifecycle assumptions.
- `pm8001_hba_info` is large and mutable across IRQ, workqueue, discovery, and EH paths; lock discipline is not encoded in the types.
- The header mixes control-plane, data-plane, and firmware-dump structures, so changes can have wide blast radius.

Study notes:
- Start with `struct pm8001_hba_info` and `struct pm8001_dispatch`; together they explain most cross-file interactions.
- `union main_cfg_table` and queue-table structs are the main firmware interface definitions visible here.
- The inline CCB helpers are important for understanding how libsas tasks map onto firmware command slots and blk-mq tags.
