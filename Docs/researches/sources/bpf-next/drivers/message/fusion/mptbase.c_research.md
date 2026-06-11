# Research: sources/bpf-next/drivers/message/fusion/mptbase.c

Source group: `group-002281-a3d8fd27c4e5`
Grouped report: `Docs/researches/groups/group-002281-a3d8fd27c4e5_research.md`

## `sources/bpf-next/drivers/message/fusion/mptbase.c`

- **Purpose:** Core Linux kernel driver for LSI Fusion MPT PCI adapters. It owns adapter discovery, PCI/MMIO setup, DMA pools, interrupt/reply dispatch, firmware bring-up/recovery, config-page access, event routing, reset orchestration, and procfs/PM glue for higher-level SPI/FC/SAS/LAN protocol drivers.

- **Primary global state:** `ioc_list` tracks live adapters; `MptCallbacks`, `MptDriverClass`, `MptEvHandlers`, `MptResetHandlers`, and `MptDeviceDriverHandlers` form the registration tables used to route replies, events, resets, and per-device hooks. `mpt_base_index` is the base-driver callback slot used for internal management traffic.

- **Module/runtime configuration:** module params gate MSI per bus (`mpt_msi_enable_spi/fc/sas`), optional channel remapping (`mpt_channel_mapping`), runtime debug level (`mpt_debug_level` via `mpt_set_debug_level`), and firmware-fault panic/halt behavior (`mpt_fwfault_debug`). Procfs support is compiled under `CONFIG_PROC_FS`; suspend/resume under `CONFIG_PM`.

- **Integration surface exported to other drivers:** registration APIs (`mpt_register`, `mpt_event_register`, `mpt_reset_register`, device-driver register/deregister), request-frame APIs (`mpt_get_msg_frame`, `mpt_put_msg_frame`, `mpt_put_msg_frame_hi_pri`, `mpt_free_msg_frame`), management/config helpers (`mpt_config`, `mpt_send_handshake_request`, `mpt_GetIocState`, `mpt_verify_adapter`), reset helpers (`mpt_HardResetHandler`, `mpt_Soft_Hard_ResetHandler`), RAID/SAS helpers, and attach/detach entry points.

- **Bring-up path:** `mpt_attach()` allocates `MPT_ADAPTER`, maps PCI resources with `mpt_mapresources()`, selects 32-bit vs 64-bit SGE helpers, creates workqueues, classifies bus/device quirks, links the adapter into `ioc_list`, detects paired “bound ports” via `mpt_detect_bound_ports()`, then calls `mpt_do_ioc_recovery()` to make firmware operational. Successful bring-up ends with IRQ enablement, event-notification enablement, optional config-page prefetch, RAID/SAS discovery helpers, and optional procfs nodes.

- **Recovery/reset core:** `mpt_do_ioc_recovery()` is the central state machine. It disables interrupts, optionally coordinates with `alt_ioc`, drives `MakeIocReady()`, fetches IOC/port facts, allocates IRQ/MSI, primes request/reply FIFOs, sends `IOCInit` and `PortEnable`, optionally uploads firmware, reenables events, and repopulates bus-specific cached state. Hard reset flows through `mpt_HardResetHandler()` and `mpt_diag_reset()`; softer recovery uses `mpt_SoftResetHandler()` and plain message-unit reset.

- **Interrupt and completion flow:** `mpt_interrupt()` drains `ReplyFifo` until `0xFFFFFFFF`. TURBO replies go through `mpt_turbo_reply()` and normal DMA replies through `mpt_reply()`. Both decode `cb_idx`/`req_idx`, find the original message frame, invoke the registered callback, optionally log IOC/loginfo state, and free the request frame when the callback returns true.

- **Management/config path:** `mptbase_reply()` handles internal replies for event notification, config, and SAS IO unit control. `mpt_config()` serializes config-page traffic with `mptbase_cmds.mutex`, builds `Config_t`, posts it, waits for completion, copies returned page headers, and can trigger reset-and-retry on timeout. Handshake-only operations use `mpt_handshake_req_reply_wait()` plus `WaitForDoorbellAck/Int/Reply()`.

- **DMA/buffer ownership model:** `PrimeIocFifos()` allocates one contiguous coherent block for reply frames, request frames, and chain buffers, then separately allocates sense buffers. `mpt_get_msg_frame()` and `mpt_free_msg_frame()` manage the request-frame free list under `FreeQlock`. `initChainBuffers()` sizes chain metadata from frame size, SGE size, chain depth, and bus queue limits. `mpt_host_page_alloc()` and firmware upload/download functions allocate extra coherent buffers when firmware requires them.

- **Bus/protocol-specific helpers visible here:** FC LAN-page prefetch (`GetLanConfigPages()`), SPI port/device/NVRAM page readers (`mpt_GetScsiPortSettings()`, `mpt_readScsiDevicePageHeaders()`), IOC page readers (`mpt_read_ioc_pg_1/3/4`, `GetIoUnitPage2()`), manufacturing page 0 caching, SAS persistent-table operations, RAID volume/physdisk config traversal, and human-readable FC/SPI/SAS log-info decoders.

- **Event/reset integration role:** `ProcessEventNotification()` performs base processing, optional event logging, protocol-driver fanout, and `EventAck` generation. Reset handlers are phase-based (`MPT_IOC_SETUP_RESET`, `PRE_RESET`, `POST_RESET`) and are fanned out through `mpt_signal_reset()` so only matching bus-class handlers run.

- **Power-management role:** `mpt_suspend()` resets the IOC to READY, disables IRQ/MSI, saves PCI state, and releases resources. `mpt_resume()` remaps resources, restores DMA/SGE helpers, applies SAS stale-doorbell workaround for some chips, and reruns IOC recovery.

- **Notable dependencies visible in this file:** Linux PCI, DMA, IRQ, workqueue, kthread, procfs, PM, and SCSI host APIs; MPI/Fusion protocol structs/macros from `mptbase.h` and `lsi/mpi_log_fc.h`; externally provided helpers/callbacks such as `mpt_findImVolumes`, `mpt_Soft_Hard_ResetHandler`, `mpt_raid_phys_disk_pg0`, and protocol-specific reset/event handlers.

- **Risks/quirks visible in code:** heavy concurrency around reset vs config/event traffic with only spinlock/mutex coordination; long polling loops may busy-wait in `NO_SLEEP` paths; callback/event/reset tables are global and used from interrupt context; reply-address reconstruction in `mpt_reply()` depends on low-DMA offset math; many hardware errata paths exist (`SAS1078` 36GB workaround, stale SAS doorbell on resume, bound dual-port coordination); `mpt_free_msg_frame()` silently suppresses double-free via `0xdeadbeaf`; `mpt_adapter_disable()` zeroes `HostPageBuffer_sz` before subtracting from `alloc_total`, so accounting becomes inaccurate.

- **Study notes:** read this file in lifecycle order: `fusion_init()` -> `mpt_attach()` -> `mpt_do_ioc_recovery()` -> `PrimeIocFifos()/SendIocInit()` -> `mpt_interrupt()/mpt_reply()` -> `mpt_config()/ProcessEventNotification()` -> `mpt_SoftResetHandler()/mpt_HardResetHandler()` -> `mpt_detach()`. The architectural pattern is “base driver owns hardware and common MPI transport; protocol drivers plug in via callback/reset/event registration.”
