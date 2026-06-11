## `sources/bpf-next/drivers/scsi/csiostor/csio_hw.h`
- Purpose: central hardware-facing header for the Chelsio FCoE driver. It defines adapter-wide limits, queue sizing, port/link state, management/event structures, interrupt modes, the top-level `struct csio_hw`, register access helpers, and public hardware APIs.
- Important symbols/config: `CSIO_MAX_PPORTS`, `CSIO_MAX_SCSI_QSETS`, `CSIO_MAX_MSIX_VECS`, queue size constants (`CSIO_FWEVT_*`, `CSIO_MGMT_*`), firmware floor `CSIO_MIN_T6_FW`, event enums `csio_evt` and `csio_hw_ev`, hardware flags `CSIO_HWF_*`, interrupt mode enum `csio_intr_mode`, and the per-port `struct link_config`.
- Core data model: `struct csio_hw` aggregates SCSI (`scsim`), WR/queue management (`wrm`), mailbox (`mbm`), management requests (`mgmtm`), lnode tree, port table `pport[]`, queue-set layout `sqset[][]`, chip ops, IRQ bookkeeping, pools, debugfs root, and cumulative stats.
- Dependencies: Linux PCI/workqueue/list/mempool APIs; SCSI FC transport; Chelsio headers `t4_hw.h`, `t4_regs.h`, `t4_msg.h`, `csio_wr.h`, `csio_mb.h`, `csio_scsi.h`, `csio_hw_chip.h`.
- Integration role: this is the shared contract consumed by init/ISR/mailbox/lnode/rnode code. Chip-specific backends hang off `chip_ops`; queue/interrupt logic uses the sizing/constants here; inline register accessors are the common MMIO path.
- Risks: many invariants are implicit rather than type-enforced, especially flag transitions, queue allocation phases (`Q_MEM_ALLOCED` vs `Q_FW_ALLOCED`), and assumptions that `vpd.cclk`, `pdev`, and `regstart` are valid. Large fixed arrays (`sqset[4][128]`, `msix_entries`) trade simplicity for memory footprint.
- Study notes: trace `csio_hw` lifecycle first, then follow `csio_config_queues()`, IRQ enable/disable, event queue processing, and lnode/rnode ownership from this struct outward.

## `sources/bpf-next/drivers/scsi/csiostor/csio_hw_chip.h`
- Purpose: chip-family abstraction layer. It defines T5/T6 device IDs, firmware filenames, memory window constants, interrupt descriptor format, and the `struct csio_hw_chip_ops` vtable used by hardware-specific implementations.
- Important symbols/config: `CSIO_HW_T5`, `CSIO_HW_T6`, firmware names `FW_FNAME_T5/T6`, config files `FW_CFG_NAME_T5/T6`, `MEMWIN_APERTURE`, `MEMWIN_BASE`, `struct intr_info`, and `struct fw_info`.
- Dependencies: depends on `csio_defs.h`, Chelsio firmware headers `t4fw_api.h` and `t4fw_version.h`, and PCI ID helpers/macros.
- Integration role: `csio_hw` stores a `chip_ops` pointer; code elsewhere delegates memory-window programming, PCIe interrupt-specific handling, flash config address lookup, MC/EDC memory reads, generic memory R/W, and debugfs external-memory exposure through this interface.
- Risks: only `extern struct csio_hw_chip_ops t5_ops` is declared here, so support breadth depends on other compilation units wiring the correct ops. Firmware/version macros are compile-time coupled to included Chelsio headers.
- Study notes: use this header as the map for what varies per ASIC generation; then compare `csio_hw_t5.c` against the interface to see the concrete responsibilities.

## `sources/bpf-next/drivers/scsi/csiostor/csio_hw_t5.c`
- Purpose: T5-specific hardware backend implementing the `csio_hw_chip_ops` hooks.
- Important symbols/logic: `csio_t5_set_mem_win()` programs PCIe memory windows; `csio_t5_pcie_intr_handler()` decodes PCIe parity/error causes through a local `intr_info[]`; `csio_t5_mc_read()`/`csio_t5_edc_read()` use BIST/backdoor registers to fetch 64-byte aligned memory lines plus ECC; `csio_t5_memory_rw()` exposes windowed firmware memory transfers; `csio_t5_dfs_create_ext_mem()` adds `mc0`/`mc1` debugfs views.
- Dependencies: common MMIO macros from `csio_hw.h`, register definitions from `t4_regs.h`, and `csio_add_debugfs_mem()` from init code.
- Integration role: this file makes debugfs memory dumping and firmware-memory inspection possible on T5 hardware, and it provides the PCIe fatal-error path used by broader interrupt handling.
- Risks: memory access requires strict 32-bit alignment and assumes register semantics are stable; window/aperture calculations are easy to misuse. The EDC helper locally defines missing register-stride macros, which is a maintenance smell because it papers over header incompleteness.
- Study notes: focus on how `chip_memory_rw()` translates abstract memory types (`MEM_EDC0`, `MEM_MC1`, etc.) into BAR-window accesses; that explains debugfs memory exposure and any later firmware dump tooling.

## `sources/bpf-next/drivers/scsi/csiostor/csio_init.c`
- Purpose: driver/module entry point and PCI lifecycle manager. It handles debugfs setup, PCI enable/disable, hardware object allocation/free, queue/resource provisioning, SCSI host instantiation, probe/remove, and PCI error recovery.
- Important symbols/logic: `csio_mem_read()` and `csio_add_debugfs_mem()` expose adapter memory through debugfs; `csio_pci_init()` sets MMIO regions, bus mastering, and DMA masks; `csio_config_queues()` allocates ingress/egress queues and requests IRQs; `csio_hw_alloc()` maps BAR0 and initializes `csio_hw`; `csio_probe_one()` performs end-to-end bring-up; `csio_remove_one()` and PCI AER callbacks coordinate orderly teardown/recovery.
- Dependencies: Linux PCI, debugfs, SCSI transport, FC transport attach/release, hardware APIs from `csio_hw.h`, queue APIs from WR code, and lnode lifecycle helpers.
- Integration role: this is the control-plane spine tying Linux device model events to Chelsio hardware state and the driver’s FC/SCSI object graph.
- Risks: teardown paths are complex and manually staged; failures after partial bring-up can leak conceptual state if not all queues/hosts/lnodes are in sync. Several flows block/unblock SCSI requests around hardware stop/start and assume lock ordering is correct. `probe` continuing in “debug mode” on `-EINVAL` from `csio_hw_start()` is notable behavior.
- Study notes: read `csio_probe_one()` and `csio_hw_alloc()` together, then the mirrored cleanup in `csio_remove_one()` and error labels. That gives the clearest high-level picture of object ownership.

## `sources/bpf-next/drivers/scsi/csiostor/csio_init.h`
- Purpose: shared init/OS glue header exposing driver identity, transport templates, INTx callback signatures, lnode host helpers, debugfs helpers, and lock-wrapped SCSI ioreq freelist helpers.
- Important symbols/config: `CSIO_DRV_AUTHOR`, `CSIO_DRV_DESC`, `CSIO_DRV_VERSION`, `csio_ln_to_shost()`, `csio_get_scsi_ioreq_lock()`, `csio_put_scsi_ioreq_lock()`, and interrupt callback prototypes `csio_scsi_intx_handler()` / `csio_fwevt_intx_handler()`.
- Dependencies: Linux PCI/Ethernet/SCSI/FC transport headers plus driver-local `csio_scsi.h`, `csio_lnode.h`, `csio_rnode.h`, `csio_hw.h`.
- Integration role: bridges OS-facing SCSI/FC host structures with driver-private lnode/ioreq objects, especially in interrupt-time completion and init/teardown code.
- Risks: the inline freelist helpers encode lock choices (`scsim->freelist_lock` vs `hw->lock`) that callers must respect; misuse elsewhere could introduce subtle IRQ-context races.
- Study notes: treat this as the interface layer between platform glue and deeper storage logic, not as an algorithm-heavy file.

## `sources/bpf-next/drivers/scsi/csiostor/csio_isr.c`
- Purpose: interrupt handling for non-data events, firmware event queues, SCSI completions, and legacy INTx/MSI multiplexing, plus MSI-X allocation/description logic.
- Important symbols/logic: `csio_nondata_isr()`, `csio_fwevt_handler()`, `csio_process_scsi_cmpl()`, `csio_scsi_isr_handler()`, `csio_fcoe_isr()` for shared INTx/MSI mode, `csio_request_irqs()`, `csio_enable_msix()`, `csio_intr_enable()/disable()`, and queue-set reduction via `csio_reduce_sqsets()`.
- Dependencies: queue processing (`csio_wr_process_iq`, `csio_get_q`), mailbox ISR handling, hardware slow interrupt handling, SCSI completion helpers, Linux IRQ and PCI vector APIs.
- Integration role: maps hardware queue completions and firmware/mailbox events into deferred work (`evtq_work`), SCSI midlayer callbacks, and mailbox completion flow. It also decides interrupt mode at runtime based on `csio_msi`, firmware queue limits, and vector availability.
- Risks: concurrency is dense here. The `CSIO_HWF_FWEVT_PENDING` flag gates worker scheduling and must stay coherent with event-queue processing. Shared INTx mode multiplexes slow interrupts, forward ingress processing, and mailbox handling in one ISR. Queue-set reduction changes CPU/vector topology dynamically.
- Study notes: first separate the three interrupt classes: non-data/mailbox, firmware event queue, and SCSI IQs. Then follow how MSI-X vs MSI/INTx changes ownership of those paths.

## `sources/bpf-next/drivers/scsi/csiostor/csio_lnode.c`
- Purpose: local-node (initiator/NPIV port) state machine and FCoE control-plane logic. It handles link up/down, VNP/FCF mailbox reads, FDMI registration, lnode discovery, management WR submission, and fan-out to rnodes/child lnodes.
- Important symbols/logic: lnode states `csio_lns_uninit/online/ready/offline`; firmware-event translation `fwevt_to_lnevt`; FDMI chain `csio_ln_fdmi_start()` -> `*_dhba_cbfn` -> `*_dprt_cbfn` -> `*_rhba_cbfn` -> `*_done`; mailbox readers `csio_ln_vnp_read*` and `csio_ln_read_fcf_*`; link handlers `csio_handle_link_up/down`; management WR builder/submitter `csio_ln_prep_ecwr()`, `csio_ln_mgmt_submit_wr()`, `csio_ln_mgmt_submit_req()`.
- Dependencies: hardware lock and event posting, mailbox helpers, FC CT/FDMI/ELS structs, rnode management, DMA coherent allocation, SCSI/transport async notifications.
- Integration role: this is the FC initiator control-plane brain for each local port or NPIV child. Firmware FCoE events enter here, mutate lnode state, trigger VNP/FCF reads, spawn or reuse rnodes, and eventually surface link/attribute changes to the FC transport and scanning logic.
- Risks: many paths intentionally drop and reacquire `hw->lock` around async notifications and registrations, so sequencing matters. FDMI request reuse through a single `ln->mgmt_req` assumes serialization. Link-up logic for new VNPI allocation appears subtle and worth reviewing carefully because it allocates a new lnode after dropping the lock.
- Study notes: start with `csio_fcoe_fwevt_handler()` and the lnode SM, then read FDMI submission flow separately. The file mixes state machine logic, mailbox orchestration, and payload construction.

## `sources/bpf-next/drivers/scsi/csiostor/csio_lnode.h`
- Purpose: declares local-node structures, flags, stats, notifications, and public APIs used by the rest of the driver.
- Important symbols/config: limits `CSIO_FCOE_MAX_NPIV`, `CSIO_FCOE_MAX_RNODES`; feature flags `CSIO_LNF_*`; transport event enum `csio_ln_fc_evt`; `struct csio_fcf_info`; `struct csio_service_parms`; main `struct csio_lnode`; notification enum `csio_ln_notify`.
- Dependencies: `linux/kref.h`, `linux/workqueue.h`, FC ELS types, and `csio_hw.h`.
- Integration role: provides the shared model for physical and NPIV lnodes, including FC identifiers, child lists, rnode list head, per-lnode stats, FDMI request storage, and FC transport-facing state.
- Risks: `struct csio_lnode` is large and multi-role; root, physical, and NPIV lnodes share one struct with behavior distinguished by pointer relationships and flags, so invariants are convention-based. Reference-counted sharing of `fcfinfo` across parent/child lnodes is important.
- Study notes: this header is best read after `csio_lnode.c`; otherwise many fields such as `fcfinfo`, `mgmt_req`, and `cln_head` are only meaningful once state transitions are understood.

## `sources/bpf-next/drivers/scsi/csiostor/csio_mb.c`
- Purpose: mailbox subsystem implementation for synchronous and asynchronous firmware commands, plus firmware event decoding for mailbox-originated messages like port updates and debug/assertion messages.
- Important symbols/logic: generic helpers `csio_mb_issue()`, `csio_mb_completions()`, `csio_mb_isr_handler()`, `csio_mb_tmo_handler()`, `csio_mb_cancel_all()`; command builders for HELLO/BYE/RESET/PARAMS/PORT/CAPS/INITIALIZE and FCoE-specific commands (VNP, FCF, link, stats); queue-allocation mailbox builders for IQ/EQ offload objects; `csio_mb_fwevt_handler()` updates `hw->pport[]` link/module state from `FW_PORT_CMD`.
- Dependencies: firmware command layout headers, MMIO mailbox registers, timer API, event queue, lnode/rnode headers for FCoE mailbox helpers, WR headers for queue provisioning.
- Integration role: this file is the firmware command transport. Driver bring-up, queue creation, link control, VNP/FCF discovery, stats, and async port status updates all pass through this layer.
- Risks: mailbox ownership/state is very manual: one outstanding `mcurrent`, optional queuing of async requests, two completion styles, and timer-driven forced completion. Bugs here can stall the whole device control plane. Some command builders depend on prior buffer contents when “cascaded.”
- Study notes: understand `csio_mb_issue()` first. It explains immediate polling vs interrupt completion, owner bits, and why many higher-level routines require `hw->lock`.

## `sources/bpf-next/drivers/scsi/csiostor/csio_mb.h`
- Purpose: mailbox API/header exposing mailbox structures, constants, command-builder prototypes, stats, and the `CSIO_INIT_MBP` initializer macro.
- Important symbols/config: `CSIO_MB_MAX_REGS`, `CSIO_MAX_MB_SIZE`, `CSIO_MB_POLL_FREQ`, `CSIO_MB_DEFAULT_TMO`, enums `csio_dev_master`, `csio_mb_owner`, `csio_dev_state`, `struct csio_mb`, `struct csio_mbm`, and the debug macro `CSIO_DUMP_MB`.
- Dependencies: Linux timer/completion, Chelsio firmware headers `t4fw_api.h`, `t4fw_api_stor.h`, and driver defs.
- Integration role: shared contract for all mailbox producers/consumers. Higher layers allocate `struct csio_mb` from mempools and call these builders before `csio_mb_issue()`.
- Risks: `CSIO_INIT_MBP` hard-resets object metadata and optionally clears the payload buffer; callers must understand when not clearing is intentional. `mb_size` varies per command and drives mailbox copy behavior, so incorrect initialization would corrupt request/response handling.
- Study notes: this header is the index of supported firmware control messages; pair each prototype with its implementation in `csio_mb.c` or with the higher-level caller in lnode/init code.

## `sources/bpf-next/drivers/scsi/csiostor/csio_rnode.c`
- Purpose: remote-node lifecycle and state machine. It matches firmware-discovered remote ports to persistent driver objects, validates parameters, registers/unregisters FC transport rports, and reacts to login/logout/device-loss events.
- Important symbols/logic: rnode states `csio_rns_uninit/ready/offline/disappeared`; firmware-event map `fwevt_to_rnevt`; lookup helpers by flowid/WWPN/port ID; deduplication logic `csio_confirm_rnode()` and `csio_rn_dup_flowid()`; parameter validation `csio_rn_verify_rparams()`; transport handoff `__csio_reg_rnode()` and `__csio_unreg_rnode()`.
- Dependencies: lnode ownership, rnode mempool from `csio_hw`, FC/FCoE wire definitions, SCSI cleanup helpers, and transport registration functions declared in `csio_rnode.h`.
- Integration role: firmware `FW_RDEV_WR` events reach lnode code, which hands the remote device entry to this file. This code decides whether the event belongs to an existing rnode, a relogin, or a new remote port, then drives SCSI target visibility.
- Risks: matching semantics are subtle and mix flowid, WWPN, port ID, and special-case well-known addresses. Incorrect matching could alias two remote ports or leak stale ones. State transitions also assume transport unregister happens before freeing and that aborted I/O cleanup is synchronized.
- Study notes: read `csio_confirm_rnode()` carefully; it is the core identity-reconciliation logic. Then read the rnode SM to see how link and PRLI/login events alter visibility.

## `sources/bpf-next/drivers/scsi/csiostor/csio_rnode.h`
- Purpose: remote-node public definitions, including rnode events, stats, roles, structure layout, and exported APIs.
- Important symbols/config: event enum `csio_rn_ev`, role flags `CSIO_RNFR_*`, `struct csio_rnode_stats`, main `struct csio_rnode`, access macros `csio_rn_flowid`, `csio_rn_wwpn`, `csio_rnode_to_lnode`.
- Dependencies: `csio_defs.h` and types pulled indirectly through included headers in users.
- Integration role: gives lnode, SCSI, and transport code a stable interface for inspecting rnode identity/state and invoking registration, event handling, and device-loss cleanup.
- Risks: like lnode, `struct csio_rnode` is stateful and multi-context. Fields such as `rdev_entry`, `host_cmpl_q`, and `role` are meaningful only under specific state/lock conditions.
- Study notes: use this header as a compact summary of what an rnode owns: firmware identity, FC identity, transport object, completion backlog, and state-machine stats.
