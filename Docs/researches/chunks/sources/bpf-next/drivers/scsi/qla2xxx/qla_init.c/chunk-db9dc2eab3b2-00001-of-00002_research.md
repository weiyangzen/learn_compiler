## `sources/bpf-next/drivers/scsi/qla2xxx/qla_init.c`

Partial chunk of the QLogic/QLogic-compatible Fibre Channel HBA initialization and discovery driver. It covers SRB lifetime handling, async login/logout and discovery flows, firmware load/reset/init paths, NVRAM parsing, ring setup, fcport lifecycle, loop/fabric discovery, and ISP abort recovery.

**Purpose**

This file is a central initialization and recovery module for the `qla2xxx` SCSI FC driver. In this chunk it coordinates:

- adapter bring-up: PCI config, chip reset/diag, flash/NVRAM reads, firmware load, queue/ring init
- FC discovery: local loop, fabric scan, GNL/GPDB/ADISC/PLOGI/PRLI flows
- port/session state: `fc_port_t` allocation, login state transitions, RSCN replay, remote port registration
- error recovery: async aborts, task management functions, ISP abort/reset, queue cleanup
- firmware support tooling: firmware dumps, FCE/EFT trace buffers, image-status handling for 27xx/28xx

**Important Symbols And Configuration**

Key entry points visible here:

- `qla2x00_initialize_adapter()` performs primary adapter setup: clears flags, configures PCI, resets chip, reads flash/NVRAM, loads firmware if needed, initializes rings, handles 84xx/8031 specifics, reads priority config, and sets driver version.
- `qla2x00_setup_chip()` loads RISC firmware, verifies checksum, executes firmware, reads firmware version/resources, initializes IOCB limits, allocates outstanding command arrays, and enables trace/dump facilities.
- `qla2x00_init_rings()` resets request/response/ATIO rings and issues firmware initialization.
- `qla2x00_fw_ready()` polls firmware state until ready, cable-down, timeout, or failure.
- `qla2x00_loop_resync()` and `qla2x00_configure_loop()` drive post-link discovery and remapping.
- `qla2x00_abort_isp()` and `qla2x00_abort_isp_cleanup()` implement major ISP error recovery.
- `qla24xx_load_risc()`, `qla81xx_load_risc()`, `qla2x00_load_risc()` load firmware from request-firmware blobs or flash, with 27xx/28xx active image and golden firmware fallback logic.

Discovery/login symbols:

- `qla2x00_async_login()`, `qla2x00_async_logout()`, `qla2x00_async_prlo()`, `qla2x00_async_adisc()`
- `qla24xx_async_gnl()`, `qla24xx_async_gpdb()`, `qla24xx_async_prli()`
- `qla24xx_handle_gnl_done_event()`, `qla24xx_handle_gpdb_event()`, `qla24xx_handle_plogi_done_event()`, `qla24xx_handle_prli_done_event()`
- `qla24xx_fcport_handle_login()` is a key state-machine dispatcher for `fc_port_t` login progression.

State/config flags and constants are heavily used:

- port flags: `FCF_ASYNC_SENT`, `FCF_ASYNC_ACTIVE`, `FCF_LOGIN_NEEDED`, `FCF_FABRIC_DEVICE`, `FCF_FCP2_DEVICE`, `FCF_FCSP_DEVICE`
- discovery states: `DSC_DELETED`, `DSC_GNL`, `DSC_GPDB`, `DSC_LOGIN_PEND`, `DSC_LOGIN_COMPLETE`, `DSC_DELETE_PEND`
- loop states and DPC bits: `LOOP_RESYNC_NEEDED`, `LOCAL_LOOP_UPDATE`, `RSCN_UPDATE`, `RELOGIN_NEEDED`, `ISP_ABORT_NEEDED`, `UNLOADING`
- topology modes: `ISP_CFG_NL`, `ISP_CFG_FL`, `ISP_CFG_N`, `ISP_CFG_F`
- module/runtime tunables visible by use: `ql2xlogintimeout`, `qlport_down_retry`, `ql2xloginretrycount`, `ql2xfwloadbin`, `ql2xfdmienable`, `ql2xrdpenable`, `ql2xsmartsan`, `ql2xallocfwdump`, `ql2xgffidenable`, `ql2xfwholdabts`, `ql2xmvasynctoatio`, `ql2xuseresexchforels`.

**Dependencies**

The chunk depends on local driver headers and shared subsystems:

- local headers: `qla_def.h`, `qla_gbl.h`, `qla_devtbl.h`, `qla_target.h`
- Linux facilities: PCI config APIs, DMA allocation, timers, completions, krefs, workqueues, spinlocks, mutexes, atomics, jiffies, vmalloc, Fibre Channel transport APIs
- hardware abstraction through `ha->isp_ops`, including `pci_config`, `reset_chip`, `chip_diag`, `nvram_config`, `load_risc`, `config_rings`, `update_fw_options`, `fabric_login`, `fabric_logout`, `enable_intrs`, `disable_intrs`
- target-mode integration through `qlt_*` helpers
- NVMe-FC integration through `qla_nvme_*` helpers
- firmware/mailbox helpers such as `qla2x00_get_adapter_id`, `qla2x00_get_firmware_state`, `qla2x00_load_ram`, `qla24xx_read_flash_data`, `qla2x00_request_firmware`

**Integration Role**

This file sits between the Linux SCSI/FC transport layer, target/NVMe support, and low-level ISP hardware operations. It translates driver events into mailbox commands, IOCBs, firmware init blocks, queue programming, and session state updates.

Important integration paths:

- `fc_port_t` discovery eventually calls `qla2x00_update_fcport()`, which registers SCSI remote ports, target sessions, and NVMe remote ports depending on active mode.
- Work events such as `QLA_EVT_GNL`, `QLA_EVT_GPDB`, `QLA_EVT_PRLI`, `QLA_EVT_NEW_SESS`, and `QLA_EVT_IIDMA` decouple discovery progression from interrupt/timer paths.
- Firmware resource counts feed `qla_init_iocb_limit()` and `qla2x00_alloc_outstanding_cmds()`, which constrain queue command tracking.
- Reset paths clear outstanding state, mark devices lost, purge mailbox commands, restart firmware, reinitialize queues, and trigger loop resync.

**Risks And Edge Cases**

- Concurrency is high risk. The code mutates `fcport` state under several locks (`sess_lock`, `work_lock`, `vport_slock`, queue locks) but also progresses via async completions, timers, and workqueues.
- SRB lifetime is sensitive. Many paths rely on comments like `ref: INIT`, `kref_put(&sp->cmd_kref, qla2x00_sp_release)`, and timeout callbacks. Double-completion or missed kref release would be severe.
- Async abort timeout handling manually removes entries from `outstanding_cmds`; stale handles or races with normal completion are important to audit.
- Generation checks (`rscn_gen`, `login_gen`, `chip_reset`) are central to avoiding stale discovery results. Any path that skips these checks may resurrect dead sessions or delete valid ones.
- Several fallback paths intentionally return success after partial failure, e.g. firmware dump template load failures can end in `QLA_SUCCESS`; study callers before treating success as “all optional data loaded.”
- Firmware/image parsing uses raw flash data, endian conversion, checksums, and size arithmetic. Overflow, invalid size, and malformed flash contents are ABI/binary-tooling-relevant.
- `qla2x00_alloc_fcport()` contains a duplicate `ct_sns` null check after successful allocation; likely harmless but worth noting.
- `qla24xx_async_gpdb()` posts GPDB work again in its `done:` failure path, which may be intentional retry behavior but can cause repeated scheduling if the blocking condition persists.
- `qla25xx_manipulate_risc_semaphore()` has force-acquire behavior for specific subsystem devices; incorrect semaphore state can affect firmware reset safety.
- The chunk ends mid-file at the start of `qla24xx_get_fcp_prio`; downstream FCP priority logic is not visible.

**Study Notes**

When reading this file, track these state machines separately:

- adapter state: offline/online, firmware stopped/started, chip reset generation
- link state: loop down/up/ready, topology, cable status
- port state: `scan_state`, `disc_state`, firmware login state, login/RSCN generations
- command state: SRB type, outstanding command handle, timer, completion, kref

The most useful call chains to follow next are:

- adapter init: `qla2x00_initialize_adapter()` → `qla2x00_setup_chip()` → `qla2x00_init_rings()` → `qla2x00_fw_ready()`
- discovery: `qla2x00_loop_resync()` → `qla2x00_configure_loop()` → local/fabric configure → login handlers
- async login: post work → async command → done event → GPDB/PRLI/ADISC → `qla2x00_update_fcport()`
- recovery: `qla2x00_abort_isp()` → cleanup → restart ISP → queue init → firmware ready → loop resync
