## `sources/bpf-next/drivers/scsi/bnx2i/bnx2i_iscsi.c`
- Purpose: main QLogic/Broadcom `bnx2i` iSCSI offload transport glue. It binds libiscsi/SCSI midlayer objects to CNIC-backed TCP/iSCSI offload endpoints, DMA resources, and firmware work queue elements.
- Important symbols: `bnx2i_iscsi_transport` and `bnx2i_host_template` are the external registration surfaces; `bnx2i_adapter_ready()` gates most operations; SG/data-path helpers (`bnx2i_map_scsi_sg`, `bnx2i_setup_write_cmd_bd_info`, `bnx2i_task_xmit`) build BD tables and WQEs; CID/endpoint lifecycle is handled by `bnx2i_setup_free_cid_que`, `bnx2i_alloc_ep`, `bnx2i_ep_connect`, `bnx2i_ep_disconnect`, `bnx2i_tear_down_conn`; session/connection creation flows through `bnx2i_session_create`, `bnx2i_conn_create`, `bnx2i_conn_bind`, `bnx2i_conn_start`.
- Dependencies: kernel SCSI/libiscsi APIs, PCI DMA coherent allocations, CNIC socket/offload callbacks, wait queues/timers/completions, and the sysfs attribute group exported from `bnx2i_sysfs.c` via `bnx2i_dev_groups`.
- Integration role: this file is effectively the driver’s control plane and data-path submission layer. It allocates the HBA, exposes iSCSI transport callbacks, maps userspace/login PDUs and SCSI commands into firmware-facing descriptors, and manages endpoint state transitions from TCP connect through full feature phase and teardown.
- Risks: error unwinding is deep and stateful across DMA buffers, CID tables, queue-pair resources, timers, and connection state; multiple wait paths (`wait_event_interruptible*`) rely on timer-driven state changes and then flush signals; endpoint list searches cast `struct list_head *` directly to `struct bnx2i_endpoint *`, which creates hidden layout coupling to the `link` member; several behaviors depend on device-generation conditionals (`5708/5709/57710`) and module globals like `sq_size`, `rq_size`, `event_coal_div`.
- Study notes: trace three end-to-end paths separately: `ep_connect -> conn_bind -> conn_start` for bring-up, `task_xmit/mtask_xmit` for I/O submission, and `hw_ep_disconnect -> tear_down_conn -> free_ep` for cleanup. The BD-table handling is central to understanding write/immediate/unsolicited data layout.

## `sources/bpf-next/drivers/scsi/bnx2i/bnx2i_sysfs.c`
- Purpose: exposes per-HBA sysfs tuning knobs for queue sizing.
- Important symbols: `bnx2i_dev_to_hba()` maps a sysfs `device` to `bnx2i_hba`; `bnx2i_show_sq_info`/`bnx2i_set_sq_info` control `hba->max_sqes`; `bnx2i_show_ccell_info`/`bnx2i_set_ccell_info` control `hba->num_ccell`; `bnx2i_dev_groups` is consumed by the SCSI host template.
- Dependencies: SCSI host/class helpers (`class_to_shost`, `iscsi_host_priv`) and constants from `bnx2i.h`.
- Integration role: lets admins change send queue and command-cell sizing before connections are active; those values are then used during HBA/session setup in `bnx2i_iscsi.c`.
- Risks: writes are rejected only by printing and returning `0` when `ofld_conns_active` is nonzero, so userspace gets a weak error signal; no extra locking protects the tunables beyond the “no active connections” check; parsing accepts only hex-style input via `sscanf(" 0x%x ")`.
- Study notes: pair this with `bnx2i_alloc_hba()` to see how defaults are selected and how sysfs overrides affect `max_sqes`, `max_cqes`, and `num_ccell`.

## `sources/bpf-next/drivers/scsi/bvme6000_scsi.c`
- Purpose: thin board-specific wrapper which instantiates the generic NCR53c700/710 SCSI core for BVME6000 hardware.
- Important symbols: `bvme6000_probe()` fills `NCR_700_Host_Parameters`, calls `NCR_700_detect()`, assigns hardcoded MMIO base/IRQ/ID, and requests the interrupt; `bvme6000_device_remove()` undoes registration; module init/exit register both the platform driver and a synthetic platform device.
- Dependencies: `53c700.h` core driver APIs, BVME6000 board constants from `asm/bvme6000hw.h`, platform bus, SCSI host core.
- Integration role: this file contributes machine-specific discovery/configuration only; all normal SCSI execution is delegated to the NCR_700 core.
- Risks: heavily hardcoded platform assumptions (`MACH_IS_BVME6000`, base address, IRQ, 40 MHz clock); failure paths collapse to `-ENODEV`, losing specificity; correctness depends on the external NCR_700 core owning most resource lifetime rules.
- Study notes: the useful part here is the contract with `NCR_700_detect()` and the minimal amount of board data needed to specialize the shared core.

## `sources/bpf-next/drivers/scsi/ch.c`
- Purpose: userspace-facing SCSI media changer driver exposing changer devices as a character device with `chio` ioctls.
- Important symbols: module params (`init`, `timeout_move`, `timeout_init`, `verbose`, `debug`, `dt_id[]`, vendor-specific slot arrays) shape runtime behavior; `scsi_changer` stores device topology and DT-element mappings; `ch_do_scsi()` is the common SCSI command executor with limited retry/sense translation; `ch_readconfig()` parses MODE SENSE page `0x1d`; `ch_position`, `ch_move`, `ch_exchange`, `ch_set_voltag`, `ch_gstatus`, and the large `ch_ioctl()` switch implement the ABI; `ch_probe()`/`ch_remove()` bind to `TYPE_MEDIUM_CHANGER`.
- Dependencies: SCSI core/eh/ioctl helpers, the changer userspace ABI in `<linux/chio.h>`, IDR, character-device registration, and a sysfs class (`scsi_changer`).
- Integration role: bridges low-level changer commands like READ ELEMENT STATUS / MOVE MEDIUM into stable ioctl operations on `/dev` nodes created with major `SCSI_CHANGER_MAJOR`.
- Risks: protocol parsing is offset-heavy and buffer-size-fixed (many 256/512-byte temporary buffers); sense-to-errno translation is partial and defaults to `-EIO`; `ch_gstatus()` performs two element-status reads per slot on success, so large changers can be slow; open/remove races are handled with `idr` + `kref` + `mutex`, but lifetime reasoning is nontrivial.
- Study notes: start with `ch_readconfig()` to understand address spaces (`firsts[]`/`counts[]`), then read the ioctl handlers, since most logic is just translating ABI structs into SCSI command blocks.

## `sources/bpf-next/drivers/scsi/constants.c`
- Purpose: shared SCSI string tables and lookup helpers for opcodes, service actions, sense keys, ASC/ASCQ text, host-byte names, and midlayer return codes.
- Important symbols: `cdb_byte0_names`, the `value_name_pair`/`sa_name_list` tables, `scsi_opcode_sa_name()`, `additional[]` + `additional_text` generated from `sense_codes.h`, `additional2[]` range-based sense descriptions, and exported helpers `scsi_sense_key_string()`, `scsi_extd_sense_format()`, `scsi_hostbyte_string()`, `scsi_mlreturn_string()`.
- Dependencies: core SCSI headers plus local inclusion of `sense_codes.h`.
- Integration role: pure decoding/diagnostic support used across the SCSI stack for logs, error reporting, and debug output.
- Risks: table coverage is only as current as the maintained constants; most lookups are linear scans; `scsi_opcode_sa_name()` can return `true` even when no specific service-action name is found, because opcode support and action-name support are separated.
- Study notes: the compact `additional[]`/`additional_text` layout is the main implementation trick here; it trades lookup speed for much smaller static data.

## `sources/bpf-next/drivers/scsi/csiostor/Kconfig`
- Purpose: build-time configuration entry for the Chelsio FCoE offload driver.
- Important symbols/configuration: `CONFIG_SCSI_CHELSIO_FCOE` is a `tristate`; depends on `PCI`, `SCSI`, and `SCSI_FC_ATTRS`; selects `FW_LOADER`; module name is `csiostor`.
- Dependencies: kernel Kconfig symbols for PCI, SCSI, FC transport attributes, and firmware loading.
- Integration role: gates compilation of the whole `drivers/scsi/csiostor` subtree and ensures firmware-loader support is present.
- Risks: no finer-grained dependency on specific Chelsio chip generations is expressed here; runtime firmware compatibility is therefore handled in code, not in Kconfig.
- Study notes: pair this with the Makefile and `csio_hw.c` firmware-loading paths.

## `sources/bpf-next/drivers/scsi/csiostor/Makefile`
- Purpose: build recipe for the Chelsio FCoE module.
- Important symbols/configuration: adds an include path into `drivers/net/ethernet/chelsio/cxgb4`; builds `csiostor.o` from `csio_attr.o`, `csio_init.o`, `csio_lnode.o`, `csio_scsi.o`, `csio_hw.o`, `csio_hw_t5.o`, `csio_isr.o`, `csio_mb.o`, `csio_rnode.o`, `csio_wr.o`.
- Dependencies: direct header coupling to the cxgb4 Ethernet driver tree.
- Integration role: shows the module is split into transport attributes, init, lnode/rnode state, SCSI path, hardware core, mailbox, interrupt, and work-request layers.
- Risks: the extra include path signals cross-subsystem internal coupling, so cxgb4 header changes can affect this driver even without local source changes.
- Study notes: this object list is the quickest map of subsystem boundaries inside `csiostor`.

## `sources/bpf-next/drivers/scsi/csiostor/csio_attr.c`
- Purpose: FC transport and sysfs-facing adaptation layer for the Chelsio FCoE driver.
- Important symbols: `csio_reg_rnode()`/`csio_unreg_rnode()` map driver rnodes to `fc_rport`s; `csio_lnode_async_event()` propagates FC events; `csio_fchost_attr_init()` and getters populate `fc_host_*` attributes; `csio_get_stats()` synthesizes `fc_host_statistics`; NPIV/vport lifecycle is handled by `csio_fcoe_alloc_vnp`, `csio_fcoe_free_vnp`, `csio_vport_create`, `csio_vport_disable`, `csio_vport_delete`; `csio_dev_loss_tmo_callbk()` converts FC transport timeouts into internal events; `csio_fc_transport_funcs` and `csio_fc_transport_vport_funcs` are the exported templates.
- Dependencies: FC transport APIs, Chelsio mailbox helpers, lnode/rnode/hw internals, firmware link-speed constants, workqueue/event infrastructure.
- Integration role: this file is the boundary between internal Chelsio state machines and Linux FC transport expectations for physical ports, remote ports, and NPIV virtual ports.
- Risks: several decisions use stringified lnode states (`csio_lnode_state_to_str`) instead of enums, which is brittle; VNP alloc/free paths retry mailbox commands with sleeps and lock drop/reacquire cycles; role updates assume `rn->rport` already exists when switching from unknown to initiator/target flags.
- Study notes: study `csio_fc_transport_funcs` first, then backtrack each callback into the local port/rport/vport implementation.

## `sources/bpf-next/drivers/scsi/csiostor/csio_defs.h`
- Purpose: common low-level definitions, helper macros, and a tiny reusable state-machine abstraction.
- Important symbols: stats helpers `CSIO_INC_STATS`/`CSIO_DEC_STATS`, `CSIO_VALID_WWN`, `CSIO_WORD_TO_BYTE`, fallback `readq`/`writeq`, list helpers, lnode event enum `csio_ln_ev`, `struct csio_sm`, and state-machine helpers `csio_set_state`, `csio_init_state`, `csio_post_event`, `csio_get_state`, `csio_match_state`, plus `CSIO_ASSERT`.
- Dependencies: generic kernel headers only.
- Integration role: shared utility header for the entire `csiostor` driver, especially its homegrown state-machine pattern.
- Risks: the state-machine typing is intentionally loose and reused via casts, so compile-time type safety is minimal; `CSIO_INC_STATS(elem, val)` ignores any numeric increment and always does `field++`; the fallback `readq`/`writeq` performs split 32-bit accesses and assumes that is acceptable on the target architecture.
- Study notes: this header explains the coding style of the rest of `csiostor`: heavy macro use, list-based state machines, and assert-driven invariants.

## `sources/bpf-next/drivers/scsi/csiostor/csio_hw.c`
- Purpose: hardware/firmware control core for the Chelsio FCoE adapter. It owns firmware interaction, flash/VPD handling, queue/event infrastructure, interrupt processing, reset paths, and the top-level hardware state machine.
- Important symbols: global tunables `csio_dbg_level`, `csio_port_mask`, `csio_evtq_sz`, `csio_msi`; flash/VPD/FW helpers like `csio_hw_seeprom_read`, `csio_hw_read_flash`, `csio_hw_write_flash`, `csio_hw_fw_dload`, `csio_hw_get_vpd_params`, `csio_hw_use_fwconfig`, `csio_hw_flash_fw`; mailbox bring-up flows `csio_do_hello`, `csio_do_bye`, `csio_do_reset`; device setup helpers `csio_get_device_params`, `csio_config_device_caps`, `csio_enable_ports`, `csio_get_fcoe_resinfo`; the hardware SM states `csio_hws_*`; interrupt handlers `csio_*_intr_handler`; async infrastructure `csio_evtq_worker`, `csio_mberr_worker`, `csio_mgmt_tmo_handler`; public lifecycle entry points `csio_hw_init`, `csio_hw_start`, `csio_hw_stop`, `csio_hw_reset`, `csio_hw_exit`.
- Dependencies: PCI config/VPD, firmware loader, Chelsio register and mailbox interfaces, WR/SGE setup, SCSI management module, workqueues, timers, chip-specific ops (`t5_ops`), and many firmware ABI constants.
- Integration role: this is the orchestrator for the entire `csiostor` subtree. Other files plug into the services it provides: queue allocation, event delivery, mailbox submission, FW capability validation, port initialization, and reset/error recovery.
- Risks: firmware upgrade/configuration paths can erase and rewrite serial flash, so failures are high-impact; many flows rely on dropping `hw->lock`, sleeping, and reacquiring around mailbox/firmware operations; the state machine is side-effect-heavy and uses flags plus list/timer cleanup, making recovery ordering delicate; slow-interrupt handling treats many parity/protocol errors as fatal and shuts hardware down aggressively.
- Study notes: read in layers. First, the state machine (`csio_hws_*`) for overall control flow. Second, firmware/flash helpers for bring-up policy. Third, event/mailbox workers for async execution. Finally, the interrupt handlers to see how hardware faults feed back into resets and teardown.
