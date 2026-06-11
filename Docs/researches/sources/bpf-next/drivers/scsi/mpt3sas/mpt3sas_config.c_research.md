# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_config.c

Source group: `group-003243-341069f0a31d`
Grouped report: `Docs/researches/groups/group-003243-341069f0a31d_research.md`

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
