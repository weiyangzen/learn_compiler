## `sources/bpf-next/drivers/scsi/qla2xxx/qla_target.h`
- Purpose: shared target-mode contract for `qla2xxx`, defining firmware IOCB layouts, target/initiator mode constants, command/session state, and the callback ABI between low-level target code and the TCM fabric module.
- Important symbols/config: `QLA2XXX_TARGET_MAGIC` / `QLA2XXX_INITIATOR_MAGIC` version gates; initiator mode enums/strings; handle-marking bits like `CTIO_COMPLETION_HANDLE_MARK`; IOCB entry types (`ATIO_TYPE7`, `CTIO_TYPE7`, ABTS types); packed firmware structs such as `atio_from_isp`, `ctio7_to_24xx`, `nack_to_isp`, `abts_*`.
- Dependencies: pulls in `qla_def.h`, `qla_dsd.h`, and later `target/target_core_base.h`; uses kernel endian types, scatterlists, workqueues, lists, atomics, and Fibre Channel ID types defined elsewhere.
- Integration role: this header is the boundary between firmware queue handling and higher target logic. `struct qla_tgt_func_tmpl` is the key interface that `tcm_qla2xxx.c` fills in so `qla_target.c` can delegate session lookup, command allocation, TMR handling, DIF handling, and frees.
- Risks: strongly ABI-sensitive packed layouts and endian fields; many bitfields/macros encode firmware protocol assumptions; comments document locking rules but enforcement is external; helpers like `fcpcmd_is_corrupted()` / `adjust_corrupted_atio()` show the code must tolerate malformed firmware input.
- Study notes: focus first on `qla_tgt`, `qla_tgt_cmd`, `qla_tgt_mgmt_cmd`, `qla_tgt_srr`, and `qla_tgt_func_tmpl`; then trace ATIO -> CTIO -> completion paths using the IOCB structs and `TRC_*` flags.

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_tmpl.c`
- Purpose: firmware-dump template executor for QLA27xx, walking a binary template and materializing a dump by reading/writing registers, RAM, queues, traces, and scratch records.
- Important symbols/config: `qla27xx_fwdt_entry_t256`..`t278` implement entry opcodes; `qla27xx_walk_template()` is the interpreter loop; `qla27xx_execute_fwdt_template()`, `qla27xx_fwdump()`, and `qla27xx_mpi_fwdump()` are the public entry points.
- Dependencies: depends on `qla_tmpl.h` for on-media template layout and opcode numbers, on `qla_def.h` for HBA/register definitions, and on many external helpers such as `qla24xx_dump_ram`, `qla24xx_pause_risc`, `qla27xx_dump_mpi_ram`, `qla2x00_post_uevent_work`.
- Integration role: consumes firmware-provided or driver-stored dump templates and populates host buffers used for firmware-dump reporting/uevents. It also updates template metadata in place with timestamp, driver version, and firmware version.
- Risks: handlers may mutate template entries when `buf` is non-NULL; failure is signaled via the sentinel `INVALID_ENTRY`; template walking without a real buffer is used for sizing, so handlers must be dual-mode safe; register writes during dump capture can affect device state.
- Study notes: the code is table-driven. Read `qla27xx_fwdt_entry_call[]`, then the validation path (`qla27xx_fwdt_template_valid()`), then the dump entry handlers grouped by resource type: I/O windows, RAM, queue snapshots, trace buffers, and conditional/template-control entries.

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_tmpl.h`
- Purpose: defines the binary format for QLA27xx firmware dump templates and per-entry payloads interpreted by `qla_tmpl.c`.
- Important symbols/config: `struct qla27xx_fwdt_template`, `struct qla27xx_fwdt_entry`; `TEMPLATE_TYPE_FWDUMP`; entry type constants `ENTRY_TYPE_*`; queue/buffer/ram-area subtype constants; `DRIVER_FLAG_SKIP_ENTRY`.
- Dependencies: uses `struct device_reg_24xx` via `IOBASE_ADDR`, Linux packed/endian types, and assumes consumers know the union member corresponding to each entry type.
- Integration role: this is effectively an on-disk/on-flash schema for firmware dump recipes. `qla_tmpl.c` interprets these entries and may write back fields like queue counts or buffer sizes into the copied template.
- Risks: flexible-array entry `t275.buffer[]` requires exact size accounting; all sizes and offsets are little-endian and trusted heavily by the executor after checksum/header validation.
- Study notes: map each `ENTRY_TYPE_*` constant here to the matching `qla27xx_fwdt_entry_t*()` function in `qla_tmpl.c`.

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_version.h`
- Purpose: central driver version definition for qla2xxx.
- Important symbols/config: string `QLA2XXX_VERSION` and split numeric components `QLA_DRIVER_MAJOR_VER`, `...MINOR...`, `...PATCH...`, `...BETA...`.
- Dependencies: none beyond preprocessor consumers.
- Integration role: consumed by code that reports or embeds the driver version, including firmware-dump metadata generation.
- Risks: manual duplication between string and numeric fields can drift if not updated together.
- Study notes: check callers that parse the version string; `qla27xx_driver_info()` expects a `a.b.c.d` format.

## `sources/bpf-next/drivers/scsi/qla2xxx/tcm_qla2xxx.c`
- Purpose: TCM fabric module for qla2xxx target mode, bridging Linux target core/configfs with qla2xxx low-level target support.
- Important symbols/config: WWN parsers/formatters; command lifecycle hooks (`tcm_qla2xxx_get_cmd`, `*_free_cmd`, `*_handle_cmd`, `*_handle_data`); session mapping helpers for S_ID and loop ID; `tcm_qla2xxx_template` callback table; `target_core_fabric_ops` instances for base and NPIV fabrics.
- Dependencies: target core (`target_core_base.h`, `target_core_fabric.h`), configfs, qla target header/ABI, `fc_vport` NPIV support, btree maps, workqueues, and many qlt_* entry points exported by qla2xxx.
- Integration role: owns configfs-visible WWNs/TPGs, builds `se_session` objects for initiators, translates ATIO/TMR traffic into target-core commands, and translates target-core completions back into CTIO/TM responses through `qlt_*`.
- Risks: concurrency is significant. Several helpers require `ha->tgt.sess_lock` or hardware lock to be held; session maps are updated in multiple tables; frees are deferred to a workqueue because release callbacks cannot tear objects down inline. WWN parsing is strict and format-sensitive.
- Study notes: read in this order: WWN parsing, `tcm_qla2xxx_template`, lport/tpg creation, session map maintenance, then command/TMR paths. The `BUILD_BUG_ON` block at module init is important: it enforces the wire-layout assumptions from `qla_target.h`.

## `sources/bpf-next/drivers/scsi/qla2xxx/tcm_qla2xxx.h`
- Purpose: private data structures for the qla2xxx TCM fabric module.
- Important symbols/config: `TCM_QLA2XXX_NAMELEN`, `TCM_QLA2XXX_DEFAULT_TAGS`; `tcm_qla2xxx_nacl`, `tcm_qla2xxx_tpg_attrib`, `tcm_qla2xxx_tpg`, `tcm_qla2xxx_fc_loopid`, `tcm_qla2xxx_lport`.
- Dependencies: target core base types, Linux btree, and `qla_target.h`.
- Integration role: stores per-initiator ACL/session linkage, per-TPG attributes, and per-lport lookup structures used by `tcm_qla2xxx.c` to find sessions quickly by FC port ID or loop ID.
- Risks: `lport_loopid_map` is a large vmalloc’d 65536-entry table; `tpg_1` is a special singleton path for non-NPIV mode; `lport_qla_tgt` is embedded but visible use in this subset is limited.
- Study notes: pair these structs with the lookup/update functions in `tcm_qla2xxx.c` to understand ownership and lifetime.

## `sources/bpf-next/drivers/scsi/qla4xxx/Kconfig`
- Purpose: Kconfig entry for the qla4xxx iSCSI HBA driver family.
- Important symbols/config: `config SCSI_QLA_ISCSI`, `tristate`; depends on `PCI && SCSI && NET`; selects `SCSI_ISCSI_ATTRS` and `ISCSI_BOOT_SYSFS`.
- Dependencies: kernel Kconfig subsystem and the selected iSCSI support options.
- Integration role: gates building/loading of the `qla4xxx` module and ensures required iSCSI sysfs infrastructure is present.
- Risks: none in code flow; build-time only.
- Study notes: use this with the Makefile to see the module composition and feature surface.

## `sources/bpf-next/drivers/scsi/qla4xxx/Makefile`
- Purpose: object list and module assembly for `qla4xxx`.
- Important symbols/config: `qla4xxx-y := ... ql4_83xx.o ... ql4_bsg.o ...`; `obj-$(CONFIG_SCSI_QLA_ISCSI) += qla4xxx.o`.
- Dependencies: tied directly to `CONFIG_SCSI_QLA_ISCSI`.
- Integration role: shows `ql4_83xx`, `ql4_attr`, `ql4_bsg`, and debug code are linked into the single module.
- Risks: build composition only; feature reachability depends on config.
- Study notes: helpful for identifying what belongs to the core driver versus optional runtime paths.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_83xx.c`
- Purpose: 83xx/8042-specific low-level support for indirect register access, flash access, IDC/driver locking, reset/restart sequencing, firmware bootstrap, interrupt control, and pause-frame handling.
- Important symbols/config: `qla4_83xx_rd/wr_reg[_indirect]`, flash lock/read helpers, `qla4_83xx_drv_lock`, `qla4_83xx_need_reset_handler`, reset-template processing (`qla4_83xx_process_reset_template` and opcode handlers), `qla4_83xx_start_firmware`, interrupt enable/disable helpers, `qla4_83xx_isp_reset`.
- Dependencies: `ql4_def.h`/`ql4_83xx.h` constants and struct layouts, `isp_ops` callbacks, flash/bootloader/reset-template data stored in device flash, and helper functions defined elsewhere such as `qla4_8xxx_device_bootstrap`, `qla4_8xxx_get_minidump`, `qla4_8xxx_ms_mem_write_128b`.
- Integration role: hardware-specific backend used by the generic qla4xxx driver through `isp_operations`; it owns the 83xx reset state machine and the template-driven restart path.
- Risks: heavy hardware side effects; lock and timeout logic is subtle; reset-template checksum logic appears counterintuitive and should be read carefully; many flows assume flash/register reads succeed and keep mutable state in `ha->reset_tmplt`.
- Study notes: break it into subsystems: register windows, flash/ROM access, IDC lock/reset ownership, reset-template interpreter, firmware start, then interrupt/pause-control routines.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_83xx.h`
- Purpose: 83xx/8042 hardware register map, flash/IDC/reset-template constants, and template/minidump data structures.
- Important symbols/config: direct/indirect register addresses (`QLA83XX_*`), reset-template opcodes, `struct qla4_83xx_reset_template_hdr`, `struct qla4_83xx_reset_entry_hdr`, `struct qla4_83xx_reset_template`, and minidump/PEX-DMA entry structs.
- Dependencies: consumed by `ql4_83xx.c` and broader qla4xxx code; relies on `struct qla8xxx_minidump_entry_hdr` from other headers not shown here.
- Integration role: defines the binary schema for reset templates read from flash and the register constants used by 83xx-specific control flows.
- Risks: this is ABI-like hardware contract data; packed structs and address constants must match firmware/hardware exactly.
- Study notes: the reset-template structs directly explain the parser in `ql4_83xx.c`; treat them as a tiny bytecode format.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_attr.c`
- Purpose: sysfs interface for qla4xxx, especially firmware dump binary access and host informational attributes.
- Important symbols/config: binary attribute `fw_dump`; read/write handlers toggle `AF_82XX_DUMP_READING` / `AF_82XX_FW_DUMPED` and may trigger reset-driven dump collection; standard `DEVICE_ATTR` show functions for firmware version, board/model info, load source, uptime, etc.
- Dependencies: qla4xxx core helpers such as `qla4xxx_alloc_fw_dump`, `qla4xxx_get_firmware_state`, `qla4xxx_about_firmware`, and 83xx reset-owner logic through `qla4_83xx_can_perform_reset`.
- Integration role: exposes operator-facing diagnostics and metadata through sysfs. The `fw_dump` binary file is the main dump retrieval control path in this subset.
- Risks: sysfs write interface multiplexes control values `0/1/2`; state is driven by adapter flags and device state, so concurrent reset/recovery can affect behavior.
- Study notes: the binary `fw_dump` path is more operationally important than the many show-only attributes.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_bsg.c`
- Purpose: vendor-specific BSG request handling for flash/NVRAM access, ACB retrieval, restore-defaults, and diagnostic mailbox/loopback operations.
- Important symbols/config: handlers `qla4xxx_read_flash`, `qla4xxx_update_flash`, `qla4xxx_read_nvram`, `qla4xxx_bsg_get_acb`, `qla4xxx_execute_diag_cmd`, `qla4xxx_execute_diag_loopback_cmd`; dispatcher `qla4xxx_process_vendor_specific()` and top-level `qla4xxx_bsg_request()`.
- Dependencies: iSCSI BSG interfaces, DMA-coherent buffers, mailbox commands, qla4xxx flash/NVRAM helpers, and 83xx loopback config helpers from `ql4_83xx.c`.
- Integration role: userspace management/diagnostic path. It translates BSG payloads into firmware operations and returns either copied buffers or mailbox status arrays.
- Risks: many operations are blocked during reset or PCI offline state, but flash-state serialization is manual (`ha->flash_state`); payload lengths and offsets are validated only per operation; loopback diagnostics temporarily reconfigure port state and wait on completions/timeouts.
- Study notes: map command IDs from `ql4_bsg.h` to handlers here, then trace any handler that delegates into mailbox or 83xx config flows.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_bsg.h`
- Purpose: numeric command definitions for qla4xxx vendor BSG requests and diagnostic subcommands.
- Important symbols/config: `QLISCSI_VND_*` request IDs and `QL_DIAG_CMD_*` diagnostic subcodes.
- Dependencies: consumed by `ql4_bsg.c` and userspace tooling that issues BSG requests.
- Integration role: defines the external command surface for vendor-specific management operations.
- Risks: pure ABI constants; mismatches with userspace tools would break management flows.
- Study notes: the enum values are sparse and grouped by operation family; pair them with switch statements in `ql4_bsg.c`.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_dbg.c`
- Purpose: debug dump helpers for buffers, legacy register blocks, and 8xxx PEG halt/program-counter state.
- Important symbols/config: `qla4xxx_dump_buffer`, `qla4xxx_dump_registers`, `qla4_8xxx_dump_peg_reg`.
- Dependencies: hardware register structs from `ql4_def.h`, debug macros from `ql4_dbg.h`, and device-family predicates like `is_qla8022`.
- Integration role: ad hoc observability for failures and low-level troubleshooting, especially when firmware or register state is suspect.
- Risks: direct register reads/writes inside debug paths; includes a likely typo-style use of bitwise `|` instead of logical `||` in adapter-family checks, though both operands are boolean-like.
- Study notes: useful mainly as a map of which registers the maintainers considered worth inspecting during failures.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_dbg.h`
- Purpose: compile-time/runtime debug macro layer for qla4xxx.
- Important symbols/config: `QL_DEBUG_LEVEL_*`, `DEBUG`, `DEBUG2`, `DEBUG2_3`, `DEBUG3`...`DEBUG9`; `QL_DEBUG_LEVEL_2` is enabled by default in this file.
- Dependencies: relies on global `ql4xextended_error_logging` at runtime for some levels.
- Integration role: controls verbosity gates used throughout the qla4xxx sources, especially `DEBUG2()` in the 83xx code and BSG paths.
- Risks: debug behavior depends on preprocessor defines and a runtime global; typo in comment/messages suggests this is lightly maintained.
- Study notes: understand that many “debug” logs are compiled in but runtime-gated, not fully compiled out.

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_def.h`
- Purpose: central qla4xxx driver header containing includes, device IDs, common macros, core structs, flags, inline helpers, and the `isp_operations` abstraction.
- Important symbols/config: device-family predicates (`is_qla40XX`, `is_qla80XX`, etc.); `struct scsi_qla_host`; `struct isp_operations`; DPC/adapter flags; queue sizing/timeouts; `struct srb`, `struct ddb_entry`, `struct qla4_83xx_reset_template` embedding; helpers like `ql4xxx_reset_active()`.
- Dependencies: pulls together most of the qla4xxx private header stack (`ql4_dbg.h`, `ql4_nx.h`, `ql4_fw.h`, `ql4_nvram.h`, `ql4_83xx.h`) plus SCSI/iSCSI kernel APIs.
- Integration role: the main internal API and state definition for the entire qla4xxx module. Almost every source here depends on this header for host state, flags, and helper predicates.
- Risks: very large shared header means broad coupling; many fields are mutable across IRQ, worker, and reset contexts; correctness depends on consistent flag semantics and locking not expressed by the type system.
- Study notes: start with `struct scsi_qla_host`, then `struct isp_operations`, then the inline family/lock/reset helpers. This header is the index into the qla4xxx codebase.
