# Research: sources/bpf-next/drivers/scsi/megaraid/megaraid_sas.h

Source group: `group-003232-cac1d70325b4`
Grouped report: `Docs/researches/groups/group-003232-cac1d70325b4_research.md`

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_sas.h`

Purpose: primary public/internal header for the MegaRAID SAS Linux SCSI driver. It defines the firmware interface contract (MFI/DCMD opcodes, status codes, frame layouts, controller/PD/LD metadata), driver instance state, ioctl ABI, and the function-pointer template used by hardware-family-specific implementations. It is effectively the protocol and object model shared across the driver.

Important symbols/configuration:
- Driver metadata: `MEGASAS_VERSION`, `MEGASAS_RELDATE`.
- Hardware identification: many `PCI_DEVICE_ID_*` and Intel/Intruder subsystem IDs plus branding strings.
- Firmware state and reset protocol: `MFI_STATE_*`, `MFI_INIT_*`, `MFI_RESET_FLAGS`, diagnostic register offsets, interrupt masks, queue capability bit offsets.
- Command protocol: `enum MFI_CMD_OP`, `enum MFI_STAT`, DCMD opcodes such as `MR_DCMD_CTRL_GET_INFO`, `MR_DCMD_LD_GET_LIST`, `MR_DCMD_PD_GET_INFO`, cache flush/shutdown/event commands.
- Packed wire structs/unions for firmware DMA mailboxes and replies: `megasas_header`, `megasas_*_frame`, `union megasas_frame`, SGL types, `megasas_register_set`.
- Controller/drive inventory and capability structures: `MR_PD_INFO`, `MR_PD_LIST`, `MR_LD_LIST`, `MR_HOST_DEVICE_LIST`, `megasas_ctrl_prop`, `megasas_ctrl_info`.
- Core runtime state: `struct megasas_instance`, `struct megasas_cmd`, `struct MR_PRIV_DEVICE`, `struct megasas_irq_context`, `struct megasas_instance_template`.
- Userspace ABI: `struct megasas_iocpacket`, `struct compat_megasas_iocpacket`, `struct megasas_aen`, ioctls `MEGASAS_IOC_FIRMWARE`, `MEGASAS_IOC_GET_AEN`.

Dependencies:
- Directly includes `<scsi/scsi_cmnd.h>` and relies heavily on kernel types/macros: `atomic_t`, `spinlock_t`, `dma_addr_t`, `__le*`, `__iomem`, `wait_queue_head_t`, `delayed_work`, `irq_poll`, `timer_list`, `Scsi_Host`, `pci_dev`, `queue_limits`, ioctl macros, flexible-array helpers, and endian bitfield conditionals.
- Many referenced types are declared elsewhere and not visible here, including `MR_DRV_RAID_MAP_ALL`, `RAID_CONTEXT`, `IO_REQUEST_INFO`, `LD_LOAD_BALANCE_INFO`, `MR_LD_RAID`, `MR_SNAPDUMP_PROPERTIES`, and `megasas_cmd_fusion`. This header is therefore part of a larger multi-header interface surface.

Integration role:
- Serves as the shared contract between generic SCSI midlayer glue, hardware-generation-specific transport code, firmware command builders, reset/watchdog logic, and userspace management tooling.
- `megasas_instance_template` abstracts series-specific operations such as interrupt handling, register access, reset, init, and command issue.
- `megasas_instance` aggregates all long-lived DMA buffers, device maps, queue state, work items, locks, timers, and capability flags needed across probe, I/O, AEN/event handling, SR-IOV heartbeat, crash dump, and reset flows.
- The packed structs and enums form the ABI with firmware; the ioctl structs form a userspace ABI that must stay layout-stable.

Risks:
- Very high ABI sensitivity: nearly every protocol struct is `__packed`; changing field order/size/alignment would break firmware or userspace interaction.
- Extensive conditional bitfields for endianness; easy source of subtle portability bugs if new flags are added incorrectly.
- Large monolithic `megasas_instance` mixes transport, discovery, reset, crashdump, SR-IOV, and performance-tuning state; lifecycle/locking mistakes are likely high impact.
- Numerous magic offsets and capability bits tie behavior to hardware register semantics; misuse can cause reset failures or DMA/interrupt issues.
- Arrays sized by constants such as `MEGASAS_MAX_PD`, `MEGASAS_MAX_MSIX_QUEUES`, `MAX_LOGICAL_DRIVES_EXT` imply memory sizing assumptions that must match firmware limits.
- Userspace ioctl compatibility is explicitly handled with native and compat variants; any divergence risks 32/64-bit management breakage.

Study notes:
- Read this header in layers: firmware states/opcodes first, then frame layouts, then inventory/capability structs, then `megasas_instance` and `megasas_instance_template`.
- Treat `megasas_ctrl_info` and `MR_PD_INFO` as authoritative capability/state payloads from firmware; many later driver decisions likely key off their flags.
- The `MFI_CAPABILITIES` and `adapterOperations*` bitfields are central to feature negotiation.
- Follow the declared function prototypes to find implementation hotspots: RAID map handling, JBOD sequence sync, target properties, crash dump, reset, watchdog, and command pool management.
- Pay attention to the distinction between MFI-series framing and Fusion/MPT-related helpers; the header supports multiple controller generations within one driver family.
