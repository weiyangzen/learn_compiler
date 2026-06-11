## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_fw.h`

- Purpose: core hardware/firmware ABI header for qla4xxx. It defines MMIO register layouts, mailbox opcodes/statuses, flash/NVRAM structures, firmware control blocks, device database entries, IOCB wire formats, and minidump/statistics payloads.
- Important symbols: `struct isp_reg`, `struct device_reg_82xx`, `struct device_reg_83xx`, `set_rmask()/clr_rmask()`, mailbox command constants like `MBOX_CMD_*`, async event constants `MBOX_ASTS_*`, `struct addr_ctrl_blk`, `struct dev_db_entry`, IOCB structs (`command_t3_entry`, `status_entry`, `passthru0`, `mbox_cmd_iocb`), and `struct qla4_8xxx_minidump_template_hdr`.
- Dependencies/configuration: relies on Linux endian types (`__le32`, `uint16_t`/`uint32_t`), SCSI types like `struct scsi_lun`, and bit macros (`BIT_0`, etc.). Several fields are explicitly firmware-endian or byte-layout sensitive.
- Integration role: every other file in this subset consumes these definitions to program registers, build DMA buffers, interpret mailbox/AEN responses, and decode queue entries. This file is effectively the contract between the driver and firmware across 40xx/82xx/83xx families.
- Risks: many structs are ABI-fragile and must match firmware exactly; `union external_hw_config_reg` uses bitfields with an in-file FIXME about endianness/platform issues; several constants are duplicated (`MBOX_CMD_SET_PORT_CONFIG`, `MBOX_ASTS_SUBNET_STATE_CHANGE`), which is harmless if identical but signals maintenance drift.
- Study notes: separate “MMIO register blocks” from “DMA payload structs” when reading this driver. `addr_ctrl_blk` and `dev_db_entry` are the key firmware-owned configuration/state objects; IOCB structs are the I/O data path; flash/NVRAM structs are persistent config/boot metadata.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_glbl.h`

- Purpose: global declaration header for the driver’s cross-file API surface.
- Important symbols: exported init/reset paths (`qla4xxx_initialize_adapter`, `qla4xxx_start_firmware`, `qla4xxx_hw_reset`), data-path hooks (`qla4xxx_send_command_to_isp`, `qla4xxx_process_response_queue`), mailbox/flash/NVRAM helpers, DDB/session helpers, and 82xx/83xx-specific operations.
- Dependencies/configuration: depends on opaque driver types from elsewhere (`struct scsi_qla_host`, `struct srb`, `struct ddb_entry`, `struct iscsi_cls_conn`, `struct bsg_job`) plus Linux IRQ typing.
- Integration role: this is the map of major subsystems. The driver uses `ha->isp_ops` plus these helpers to swap implementations across hardware generations while keeping a common call graph.
- Risks: the interface is broad and lightly encapsulated; several functions have long parameter lists (`qla4xxx_get_fwddb_entry`) or duplicate declarations (`qla4xxx_intr_handler`, `qla4xxx_disable_acb`, `qla4xxx_set_acb`, `qla4xxx_get_acb`), which suggests header sprawl and maintenance overhead.
- Study notes: use this file as an index. The main execution clusters visible here are adapter init/reset, mailbox control plane, IOCB data path, interrupt handling, DDB/session management, and 8xxx IDC/minidump support.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_init.c`

- Purpose: adapter bring-up, firmware start/initialization, queue/ring setup, local state initialization, minidump buffer allocation, and DDB state-transition handling.
- Important symbols: `qla4xxx_init_rings`, `qla4xxx_get_sys_info`, `qla4xxx_fw_ready`, `qla4xxx_init_firmware`, `qla4xxx_start_firmware`, `qla4xxx_initialize_adapter`, `qla4xxx_ddb_change`, `qla4xxx_flash_ddb_change`, and `qla4xxx_login_flash_ddb`.
- Dependencies/configuration: uses mailbox helpers from `ql4_mbx.c`, NVRAM helpers from `ql4_nvram.c`, inline interrupt helpers, flash DMA reads, and `ha->isp_ops` for generation-specific PCI/fw operations.
- Integration role: this is the top-level orchestration file. `qla4xxx_initialize_adapter()` is the visible entry point: configure PCI, disable interrupts, start firmware, query firmware/system info, initialize local state, then initialize firmware control blocks and optionally rebuild DDB state.
- Risks: several chip checks use bitwise `|` instead of logical `||`; `qla4xxx_process_ddb_changed()` always returns `QLA_ERROR` regardless of success path; `qla4xxx_login_flash_ddb()` can reserve/map a firmware DDB index before `conn_open`, so failures can leave partially established software state.
- Study notes: the readiness path is firmware-state driven, not just reset-driven. `qla4xxx_fw_ready()` loops on `MBOX_CMD_GET_FW_STATE`, handles `CONFIG_WAIT` by pushing an IFCB, and has special DHCP/IPv6 wait heuristics before declaring the adapter usable.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_inline.h`

- Purpose: small inline helpers for hot-path DDB lookup, interrupt enable/disable, and CHAP type decoding.
- Important symbols: `qla4xxx_lookup_ddb_by_fw_index`, `__qla4xxx_enable_intrs`, `__qla4xxx_disable_intrs`, public locked wrappers `qla4xxx_enable_intrs`/`qla4xxx_disable_intrs`, and `qla4xxx_get_chap_type`.
- Dependencies/configuration: depends on `MAX_DDB_ENTRIES`, `INVALID_ENTRY`, interrupt register definitions from `ql4_fw.h`, and `ha->hardware_lock`.
- Integration role: used by ISR and control-path code to convert firmware indices into in-memory DDBs and to toggle legacy interrupt masks in a chip-aware way.
- Risks: DDB lookup relies on a pointer sentinel cast (`(struct ddb_entry *)INVALID_ENTRY`) rather than a stronger typed state marker; chip tests again use bitwise `|`; `__qla4xxx_*intrs` assume the caller already holds the hardware lock.
- Study notes: there is a deliberate split between lockless internal helpers and lock-taking public wrappers. The DDB map is a flat firmware-index table, so correctness depends on all insertion/removal paths maintaining the sentinel discipline.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_iocb.c`

- Purpose: request-ring management and IOCB construction for SCSI commands, markers, passthrough iSCSI PDUs, and mailbox-as-IOCB ping requests.
- Important symbols: `qla4xxx_space_in_req_ring`, `qla4xxx_get_req_pkt`, `qla4xxx_send_marker_iocb`, `qla4xxx_build_scsi_iocbs`, `qla4xxx_send_command_to_isp`, `qla4xxx_send_passthru0`, `qla4xxx_send_mbox_iocb`, and per-generation queue/complete functions.
- Dependencies/configuration: depends on request/response ring indices in `ha`, DMA-mapped scatterlists, SCSI command tags, IOCB struct layouts from `ql4_fw.h`, and `ha->isp_ops->queue_iocb()/rd_shdw_req_q_out()`.
- Integration role: this is the transmit-side data path. It turns Linux SCSI and iSCSI task objects into firmware queue entries and notifies the adapter by advancing the hardware producer register/doorbell.
- Risks: queue accounting is entirely manual (`request_in`, `req_q_count`, `iocb_cnt`) and easy to desynchronize; continuation entries are not zeroed before use; `qla4_82xx_queue_iocb()` computes `dbval` but ultimately writes only `ha->request_in`, which suggests stale or simplified doorbell logic.
- Study notes: the entry-count model matters. One command IOCB carries `COMMAND_SEG` DS segments; extra SG entries spill into `ET_CONTINUE` IOCBs, so `qla4xxx_calc_request_entries()` determines both ring-space checks and `hdr.entryCount`.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_isr.c`

- Purpose: interrupt handling, response queue draining, status/sense decoding, mailbox/AEN processing, IRQ setup/teardown, and deferred DDB-change queueing.
- Important symbols: `qla4xxx_status_entry`, `qla4xxx_status_cont_entry`, `qla4xxx_process_response_queue`, `qla4xxx_isr_decode_mailbox`, `qla4xxx_intr_handler`, `qla4_82xx_intr_handler`, `qla4_83xx_intr_handler`, `qla4_8xxx_default_intr_handler`, `qla4xxx_process_aen`, and `qla4xxx_request_irqs`.
- Dependencies/configuration: depends on `ha->isp_ops`, ISR-visible register blocks, SCSI midlayer helpers (`scsi_set_resid`, `iscsi_session_failure`, `iscsi_conn_login_event`), workqueues/completions, and the AEN mailbox constants from `ql4_fw.h`.
- Integration role: this is the receive-side bridge from firmware back into the Linux SCSI/iSCSI stack. It translates completions, senses, timeouts, queue-full conditions, link changes, DDB changes, and firmware faults into driver flags, work items, and midlayer state changes.
- Risks: AEN processing is split between immediate interrupt-time handling and a fixed-size deferred queue; overflow explicitly loses events. Unknown response types or bad SRB handles trigger adapter reset. IRQ-mode selection is asymmetric: 82xx cannot fall back to legacy INTx.
- Study notes: mailbox traffic is multiplexed into synchronous command completion and async event streams by status code ranges. DDB change AENs are intentionally queued for DPC-style processing, while link/fatal/IP-state events mutate driver state directly in interrupt context.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_mbx.c`

- Purpose: mailbox command engine plus concrete wrappers for firmware state queries, IFCB management, DDB operations, flash/NVRAM access, CHAP management, crash/event logs, ACB handling, port config, and IDC control.
- Important symbols: `qla4xxx_mailbox_command`, `qla4xxx_get_ifcb`, `qla4xxx_initialize_fw_cb`, `qla4xxx_get_firmware_state`, `qla4xxx_get_firmware_status`, `qla4xxx_get_fwddb_entry`, `qla4xxx_set_ddb_entry`, `qla4xxx_get_flash`, `qla4xxx_about_firmware`, `qla4xxx_get_chap_index`, `qla4_84xx_config_acb`, and `qla4_83xx_post_idc_ack`.
- Dependencies/configuration: uses `ha->mbox_sem`, flag bits (`AF_MBOX_COMMAND`, `AF_MBOX_COMMAND_DONE`, `AF_FW_RECOVERY`, etc.), completions, DMA-coherent buffers, firmware opcodes from `ql4_fw.h`, and session data from the iSCSI layer.
- Integration role: this is the main firmware control plane. Most non-I/O driver actions route through this file, and many init/error-recovery flows depend on its timeout/reset behavior.
- Risks: timeout handling is aggressive and schedules full adapter reset; several wrappers trust firmware-reported sizes and DMA payload content. Visible correctness hazards include `qla4xxx_get_fwddb_entry()` masking `connection_id` with `0x00FF`, `qla4xxx_get_chap()` returning `ret == 0` even when no valid CHAP cookie is found, and `strcpy()` use on firmware-populated strings in `qla4xxx_about_firmware()`.
- Study notes: first understand `qla4xxx_mailbox_command()`. It serializes mailbox access, chooses polling vs interrupt completion based on adapter state, and uses the ISR to fill `ha->mbox_status`. Most higher-level wrappers are thin command-packers around that mechanism.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_nvram.c`

- Purpose: low-level EEPROM/NVRAM bit-banging for 40xx-era adapters and hardware semaphore helpers for flash/NVRAM/shared resource arbitration.
- Important symbols: `eeprom_cmd`, `eeprom_readword`, `rd_nvram_word`, `rd_nvram_byte`, `qla4xxx_is_nvram_configuration_valid`, `ql4xxx_sem_spinlock`, `ql4xxx_sem_lock`, and `ql4xxx_sem_unlock`.
- Dependencies/configuration: depends on EEPROM geometry/constants from `ql4_nvram.h`, register access helpers like `isp_nvram()`/`isp_semaphore()`, and `ha->hardware_lock`.
- Integration role: used during early bring-up to validate and read persistent board configuration, and during flash/NVRAM operations to coordinate ownership with firmware/other functions.
- Risks: hardware access is timing-sensitive and serialized manually; checksum validation only checks additive sum-to-zero, so it proves integrity weakly; callers must respect locking expectations around raw NVRAM reads.
- Study notes: `fm93c56a_*` functions are direct serial EEPROM transactions implemented in software by toggling DO/CS/CLK bits. The semaphore helpers use register “mask in upper 16 bits / value in lower bits” conventions that match `set_rmask()` semantics elsewhere.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_nvram.h`

- Purpose: EEPROM/flash command constants and packed persistent-layout structs for 4010/4022 family NVRAM images.
- Important symbols: FM93Cxx geometry/opcode macros, Auburn EEPROM line-state bits, `struct bios_params`, `struct eeprom_port_cfg`, `struct eeprom_function_cfg`, and the large `struct eeprom_data` union with `isp4010` and `isp4022` layouts.
- Dependencies/configuration: tightly coupled to raw EEPROM offsets and hardware generation. Many field comments are offset-based, and both union members are `__attribute__((packed))`.
- Integration role: allows init code to interpret stored board IDs, model strings, serial numbers, MACs, subsystem IDs, boot parameters, and external hardware config values pulled from EEPROM.
- Risks: layout is ABI-sensitive and assumes compiler packing exactly matches hardware storage; bitfields in `struct bios_params` and mixed-endian multi-byte fields can be fragile across architectures/toolchains if misused.
- Study notes: read this as an on-flash schema, not a normal in-memory config model. The comments with offsets (`x00`, `x1FE`, etc.) are the critical source of truth for how `rd_nvram_word()` data is supposed to be interpreted.
