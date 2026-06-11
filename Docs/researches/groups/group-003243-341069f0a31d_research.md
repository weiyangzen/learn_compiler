## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_base.h`

Defines the core ABI and shared driver contract for the `mpt3sas`/`mpt2sas` SCSI HBA driver: firmware-facing constants, device/topology data structures, adapter state, callback types, and cross-module function prototypes. This header is the structural center of the driver subset.

Important symbols/configuration:
- Driver/version identity: `MPT3SAS_DRIVER_VERSION`, `MPT2SAS_DRIVER_VERSION`, branding/SSDID tables for Intel/Dell/Cisco/HP OEM boards.
- Queue/depth tuning: `MPT3SAS_SG_DEPTH`, `MPT3SAS_SATA_QUEUE_DEPTH`, `MPT3SAS_SAS_QUEUE_DEPTH`, `MPT3SAS_NVME_QUEUE_DEPTH`, `MPT3SAS_KDUMP_SCSI_IO_DEPTH`, `MPT3SAS_HIGH_IOPS_REPLY_QUEUES`.
- Timeout/config knobs: coredump/time-sync constants, NVMe abort timeout bounds, shutdown timeout, combined reply queue constants.
- Command lifecycle flags: `MPT3_CMD_*` drive internal command state machines shared by config/control/reset paths.
- Trigger/diag support: `htb_rel_query`, trigger page structs, diag buffer flags, `MPT_DRV_SUPPORT_BITMAP_*`, `MPT_DRV_INTERNAL_FIRST_PE_ISSUED`.

Key data structures:
- Device model: `MPT3SAS_TARGET`, `MPT3SAS_DEVICE`, `_sas_device`, `_pcie_device`, `_raid_device`, `_boot_device`.
- Topology model: `_sas_port`, `_sas_phy`, `_sas_node`, `_enclosure_node`, `virtual_phy`, `hba_port`.
- Queue/tracker model: `pcie_sg_list`, `chain_tracker`, `chain_lookup`, `scsiio_tracker`, `request_tracker`, `adapter_reply_queue`, `io_uring_poll_queue`.
- Firmware facts/config cache: `mpt3sas_facts`, `mpt3sas_port_facts`, manufacturing page 10/11 structs.
- Adapter-wide state: `struct MPT3SAS_ADAPTER` aggregates PCI/MMIO handles, workqueues, lists, DMA pools, reply queues, callback indices, cached config pages, diag buffers, transport state, and function-pointer dispatch for SG building and SMID posting.

Dependencies:
- MPI/MPT firmware protocol headers: `mpi2*.h` define request/reply/config page layouts and constants.
- Linux kernel/SCSI transport APIs: `scsi_host`, `scsi_target`, `sas_rphy`, `irq_poll`, `pci_dev`, DMA pool types, workqueues, locks, `kref`.
- Local modules: debug, trigger diagnostics/pages, and cross-module APIs in base/scsih/config/ctl/transport code.

Integration role:
- Other compilation units include this header to share the same object layouts and callback signatures. `mpt3sas_config.c` uses `MPT3SAS_ADAPTER`, `_internal_cmd`, SG builder pointers, and the exported base/config APIs declared here.
- Function pointers in `MPT3SAS_ADAPTER` abstract hardware generation differences: MPI vs IEEE SGs, NVMe PRP construction, register reads, MSI-X queue selection, and request descriptor posting.
- The prototypes split the driver into subsystems: base lifecycle/reset, SCSI host integration, config-page access, transport/SAS topology, ioctl/control, debugfs, and trigger handling.

Risks:
- This header is heavily stateful: many locks/lists/flags must be kept coherent across interrupt, workqueue, and reset contexts.
- Large shared structs such as `MPT3SAS_ADAPTER` are effectively ABI inside the driver; field ordering/semantics matter across modules.
- Several fields represent firmware-owned or DMA-backed memory. Mis-sized buffers, wrong queue depths, or stale SMID bookkeeping would likely corrupt firmware communication.
- Reference counting for `_sas_device` and `_pcie_device` is explicit; callers must pair `*_get`/`*_put` correctly.
- There is visible duplication/legacy accretion (`MPT3SAS_COREDUMP_LOOP_DONE` defined twice, very large mixed-responsibility adapter struct), which increases maintenance risk.

Study notes:
- Read this header as the driver map: first understand `MPT3SAS_ADAPTER`, then the request/reply tracker structs, then the topology/device structs.
- Separate “firmware protocol objects” from “OS-facing objects”: MPI structs come from included headers; this file wraps them in Linux driver state.
- The callback indices (`*_cb_idx`) and `MPT_CALLBACK` mechanism are central to how completions are demultiplexed.

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_config.c`

Implements the firmware configuration-page access layer. The visible subset provides a generic config request engine plus many thin wrappers for reading/writing specific MPI config pages and persistent trigger pages.

Purpose and flow:
- `_config_request()` is the main transaction path: serialize via `ioc->config_cmds.mutex`, allocate DMA-safe page memory if needed, submit a `Mpi2ConfigRequest_t`, wait for completion, validate reply/config page identity, copy data, and optionally trigger IOC reset handling on timeout/fault.
- `mpt3sas_config_done()` is the completion callback that marks `ioc->config_cmds` complete, copies the reply frame into the internal buffer, and wakes the waiter.
- Public helpers such as `mpt3sas_config_get_manufacturing_pg0()`, `mpt3sas_config_get_iounit_pg1()`, `mpt3sas_config_get_sas_device_pg0()`, `mpt3sas_config_get_pcie_device_pg2()` are mostly two-step wrappers:
  1. issue `MPI2_CONFIG_ACTION_PAGE_HEADER`
  2. issue `MPI2_CONFIG_ACTION_PAGE_READ_CURRENT` or write action.

Important symbols/configuration:
- `MPT3_CONFIG_PAGE_DEFAULT_TIMEOUT` is the standard timeout for config transactions.
- `MPT3_CONFIG_COMMON_SGLFLAGS` and `MPT3_CONFIG_COMMON_WRITE_SGLFLAGS` build the single-SGE config-page DMA mapping.
- `struct config_request` abstracts temporary DMA page storage, reusing `ioc->config_page` when the request fits.
- `_config_display_some_debug()` decodes page type/ext page type for human-readable logging, keyed by `ioc->logging_level & MPT_DEBUG_CONFIG`.

Dependencies:
- Relies directly on `mpt3sas_base.h` contracts:
  - request/reply frame access: `mpt3sas_base_get_msg_frame()`, `mpt3sas_base_get_reply_virt_addr()`
  - SMID lifecycle: `mpt3sas_base_get_smid()`, `mpt3sas_base_free_smid()`, `ioc->put_smid_default`
  - timeout/reset handling: `mpt3sas_wait_for_ioc()`, `mpt3sas_base_check_cmd_timeout()`, `mpt3sas_base_check_for_fault_and_issue_reset()`, `mpt3sas_base_hard_reset_handler()`
  - SG construction: `ioc->base_add_sg_single`, `ioc->build_zero_len_sge_mpi`
- Uses MPI page-version and page-type constants from the firmware headers.
- Uses kernel DMA APIs (`dma_alloc_coherent`, `dma_free_coherent`), completions, mutexes, and endian helpers.

Integration role:
- This file is the configuration backend for the rest of the driver. Other modules can query manufacturing pages, IOC/IO unit pages, SAS/PCIe device pages, RAID metadata, and persistent trigger pages without duplicating transport logic.
- Cached structures in `MPT3SAS_ADAPTER` like `manu_pg10`, `manu_pg11`, `ioc_pg8`, `iounit_pg*` are populated through these helpers.
- Trigger update helpers (`mpt3sas_config_update_driver_trigger_pg1/2/3/4`) bridge runtime trigger structures (`SL_WH_*`) to persistent firmware trigger pages.

Notable implementation details:
- `_config_request()` performs strong sanity checks on returned page type and ext-page type, and calls `panic()` on mismatches. This treats malformed firmware replies as fatal corruption rather than recoverable errors.
- Retry logic is limited to two retries, mainly for reset-raced timeouts.
- Writes to some persistent pages follow a two-stage pattern: `PAGE_WRITE_CURRENT` then `PAGE_WRITE_NVRAM`.
- `mpt3sas_config_get_volume_handle()` iterates RAID config page 0 entries until it finds a matching physical-disk handle or a hot spare marker.

Risks:
- Fatal `panic()` on reply/config mismatch is safe for catching firmware corruption but harsh operationally.
- `_config_request()` is single-threaded through `ioc->config_cmds`; callers that assume concurrent config access will serialize or fail with `-EAGAIN`.
- Some write helpers ignore the return value of the first write stage before issuing NVRAM write (`_config_request(...)` without assignment), so intermediate failures may be masked until the second step.
- `mpt3sas_config_get_volume_handle()` loops until firmware stops returning new config numbers; correctness depends on firmware advancing `ConfigNum`.
- Memory sizing is derived from firmware-reported `PageLength`/`ExtPageLength`; bad firmware lengths could stress the DMA allocation path.

Study notes:
- The file is highly repetitive by design; the main thing to study is `_config_request()`. Most exported helpers are parameterized wrappers around it.
- Track the difference between page header fetch and page content fetch; many MPI pages require the header first to learn size/version.
- The trigger-page update functions are the most stateful part after `_config_request()`: they modify page 0 validity bits and page 1-4 payloads in tandem.
