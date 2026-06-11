## `sources/bpf-next/drivers/scsi/pmcraid.c`
- Purpose: full PCI/SCSI low-level driver for PMC Sierra MaxRAID adapters; owns probe/remove, DMA buffer setup, command submission/completion, reset/recovery, resource discovery, AEN delivery, and management interfaces.
- Important symbols/config: module params `log_level`, `debug`, `disable_aen`, `pmcraid_enable_msix`; `pmcraid_host_template`; `pmcraid_pci_table`; command-pool helpers (`pmcraid_get_free_cmd`, `_pmcraid_fire_command`); reset FSM in `pmcraid_ioa_reset`; HCAM/AEN paths (`pmcraid_send_hcam`, `pmcraid_process_ccn`, `pmcraid_process_ldn`); generic-netlink family `pmcraid_event_family`; char device/ioctl path.
- Dependencies: Linux PCI, DMA pools, SCSI midlayer, generic netlink, tasklets/workqueues/timers, plus hardware layout/macros from `pmcraid.h`. Firmware-facing behavior is driven by MMIO doorbells/registers and packed DMA control blocks.
- Integration role: bridges controller firmware resources into Linux SCSI devices, exposes controller state/events to user space, and coordinates asynchronous firmware notifications with deferred host add/remove via `worker_q`.
- Risks: concurrency is dense and cross-context (ISR, tasklet, timer, workqueue, EH thread, ioctl); reset sequencing is easy to break. Source-visible issues include unchecked `pmcraid_send_hcam()` use after `pmcraid_init_hcam()` can return `NULL`, `pmcraid_process_ldn()` tests `ccn.ignore` instead of `ldn.ignore`, and `pmcraid_remove()` never decrements `pmcraid_adapter_count`.
- Study notes: trace the lifecycle `probe -> reset_bringup -> identify_hrrq -> get_fwversion -> querycfg -> init_res_table -> set_timestamp -> set_supported_devs`; then separately trace normal I/O (`queuecommand -> build_ioadl -> tasklet -> pmcraid_io_done`) and reset/error recovery.

## `sources/bpf-next/drivers/scsi/pmcraid.h`
- Purpose: firmware/driver contract header defining MMIO bit meanings, command opcodes, IOASC codes, packed DMA structures, per-adapter/per-command state, ioctl headers, and logging helpers.
- Important symbols/config: `pmcraid_ioarcb`, `pmcraid_ioasa`, `pmcraid_control_block`, `pmcraid_config_table{,_entry,_entry_ext}`, `pmcraid_cmd`, `pmcraid_instance`, `pmcraid_resource_entry`, reset-state bits, HCAM/LDN/CCN structs, and `pmcraid_ioasc_error_table`.
- Dependencies: kernel type/endian annotations, SCSI core types, netlink/genetlink types, cdev support. Layout/alignment attributes are ABI-critical because these structs are DMAed to firmware.
- Integration role: centralizes all binary-tooling-relevant definitions used by `pmcraid.c`; also defines user-facing ioctl signature and event message headers shared with user space.
- Risks: packed/aligned structs plus mixed `__le`/`__be` fields make endian/layout mistakes high-impact; the header also contains duplicated/typo-prone error-table entries and many magic constants whose correctness depends on firmware documentation not shown here.
- Study notes: treat this file as the hardware map first, then read `pmcraid.c` against it; understanding `request_flags*`, HRRQ toggle semantics, and resource-address macros unlocks most of the implementation.

## `sources/bpf-next/drivers/scsi/ppa.c`
- Purpose: low-level parallel-port SCSI host driver for the Iomega PPA3/ZIP interface, implementing port arbitration, protocol handshakes, polled command execution, and parport attach/detach glue.
- Important symbols/config: `ppa_struct`; module param `mode`; arbitration helpers (`ppa_pb_claim`, `ppa_pb_dismiss`, `ppa_wakeup`); transfer helpers (`ppa_wait`, `ppa_in`, `ppa_out`); state machine `ppa_engine`; deferred pseudo-interrupt handler `ppa_interrupt`; probing path `ppa_init`/`device_check`.
- Dependencies: parport subsystem, SCSI midlayer, delayed work, raw port I/O helpers/macros from `ppa.h`. The driver relies on direct register twiddling rather than DMA or real interrupts.
- Integration role: registers as a `parport_driver`, claims a port-backed device, then exposes it as a single-command SCSI host (`can_queue = 1`) whose progress is advanced by scheduled work rather than hardware IRQs.
- Risks: heavy busy-waiting and jiffy-based polling make timing sensitive; only one outstanding command exists; `/proc` tuning via `ppa_write_info()` has minimal validation; abort/reset support is limited because the transport cannot reliably send SCSI MESSAGE phase control.
- Study notes: read the phase machine in `ppa_engine()` with `ppa_scsi_pointer(cmd)->phase` as the key state, then inspect `ppa_completion()` for the real data-path behavior and performance tradeoffs.

## `sources/bpf-next/drivers/scsi/ppa.h`
- Purpose: private hardware/protocol header for the PPA driver, defining modes, timeouts, register-access macros, connection flags, and the `ppa_engine()` prototype.
- Important symbols/config: mode constants `PPA_*`, `PPA_MODE_STRING`, timeout/burst constants, `IN_EPP_MODE`, `CONNECT_*`, and the `r_*`/`w_*` raw I/O macros over parport register offsets.
- Dependencies: classic kernel/parport/SCSI headers plus `asm/io.h`; this is tightly coupled to x86-style port I/O semantics.
- Integration role: concentrates the transport-specific constants used throughout `ppa.c`, especially for autodetection and nibble/PS2/EPP transfer selection.
- Risks: macro-heavy register access has no type safety and hides side effects; `PPA_MODE_STRING` is defined in a header as a TU-local static array; timing constants are fixed compile-time heuristics for fragile hardware behavior.
- Study notes: this file is best read before `ppa.c` to decode magic values like controller writes and mode checks; it is effectively the protocol legend for the driver.

## `sources/bpf-next/drivers/scsi/ps3rom.c`
- Purpose: SCSI host driver for PS3 optical storage, translating Linux SCSI commands into LV1 storage/ATAPI hypervisor calls with a bounce buffer and async completion IRQ.
- Important symbols/config: `ps3rom_private`, `lv1_atapi_cmnd_block`, `BOUNCE_SIZE`/`PS3ROM_MAX_SECTORS`, `ps3rom_queuecommand_lck`, optimized `READ_10`/`WRITE_10` paths via `lv1_storage_{read,write}`, generic ATAPI path via `ps3rom_atapi_request`, and completion IRQ `ps3rom_interrupt`.
- Dependencies: PS3 LV1 call interface, `ps3stor` helpers, system-bus registration, and SCSI midlayer APIs. The code assumes one device/LUN and uses a hypervisor-owned async tag.
- Integration role: registers a `ps3_system_bus_driver`, creates one `Scsi_Host` per ROM device, and marshals data through `dev->bounce_buf` because firmware interfaces operate on contiguous buffers.
- Risks: only one command may be active (`curr_cmd`, `can_queue = 1`); bounce-buffer size caps transfer size; ATAPI packet length is fixed to 12 bytes; transport failures are often surfaced as generic `DID_ERROR`/`ILLEGAL_REQUEST`, which may limit diagnosability.
- Study notes: follow the split between block I/O fast path and generic ATAPI path; the interrupt handler is the main completion decoder, especially `decode_lv1_status()` and the sense-building path.

## `sources/bpf-next/drivers/scsi/qedf/Kconfig`
- Purpose: Kconfig entry that gates building the QLogic FastLinQ FCoE initiator driver.
- Important symbols/config: `config QEDF` as a tristate; dependencies on `PCI`, `SCSI`, `QED`, `LIBFC`, `LIBFCOE`; selected subfeatures `QED_LL2` and `QED_FCOE`.
- Dependencies: ties the driver to the QED NIC core plus libfc/libfcoe protocol stacks; build availability depends on that ecosystem being enabled.
- Integration role: the feature switch for the whole `drivers/scsi/qedf/` subtree and its firmware helper objects.
- Risks: this file is small, but the config coupling is strict; any mismatch between QEDF and QED feature selections will surface as build/link issues rather than runtime logic here.
- Study notes: use it as the top-level dependency map before reading the implementation files.

## `sources/bpf-next/drivers/scsi/qedf/Makefile`
- Purpose: object list for the QEDF driver and conditional inclusion of debugfs support.
- Important symbols/config: `obj-$(CONFIG_QEDF) := qedf.o`; core object aggregation in `qedf-y`; optional `qedf_debugfs.o` under `CONFIG_DEBUG_FS`.
- Dependencies: directly mirrors `CONFIG_QEDF` and assumes the listed compilation units provide the full driver, including the firmware helper objects in this work item.
- Integration role: shows where `drv_scsi_fw_funcs.*` and `drv_fcoe_fw_funcs.*` fit: they are linked into the monolithic `qedf.o` rather than built as standalone libraries.
- Risks: build composition is straightforward; the main value is revealing layering, not behavior. Missing or reordered object dependencies would affect link-time symbol resolution.
- Study notes: useful as a roadmap for what the rest of the QEDF driver probably contains, especially that these helper files are support code under `qedf_main/io/fip/els`.

## `sources/bpf-next/drivers/scsi/qedf/drv_fcoe_fw_funcs.c`
- Purpose: initializes firmware-facing FCoE task contexts and send-queue entries for initiator read/write, unsolicited midpath, abort, cleanup, and sequence-recovery operations.
- Important symbols/config: `init_common_sqe`; `init_initiator_rw_fcoe_task`; `init_initiator_midpath_unsolicited_fcoe_task`; `init_initiator_abort_fcoe_task`; `init_initiator_cleanup_fcoe_task`; `init_initiator_sequence_recovery_fcoe_task`; constant `FCOE_RX_ID`.
- Dependencies: HSI/layout types from `qedf_hsi.h` and QED common headers, plus SCSI SGL helpers from `drv_scsi_fw_funcs.h`. Most writes are via `cpu_to_le*()` and `SET_FIELD()` into storm context structs.
- Integration role: this is the driver-to-firmware marshalling layer: it converts generic task parameters into exact context memory and WQE flags expected by the QED FCoE offload engine.
- Risks: no argument validation is visible; correctness depends on exact bitfield placement, endian conversion, and firmware interpretation. The functions preserve only `ystorm_ag_context.byte0` across `memset()`, so callers depend on that single retained field being enough.
- Study notes: compare read/write and midpath initializers side by side to see which storm owns Tx vs Rx SGL state; `slow_sgl` selection is delegated to `drv_scsi_fw_funcs.c`.

## `sources/bpf-next/drivers/scsi/qedf/drv_fcoe_fw_funcs.h`
- Purpose: public interface for the QEDF FCoE firmware helper layer.
- Important symbols/config: `struct fcoe_task_params` and prototypes for the five `init_initiator_*_fcoe_task()` helpers.
- Dependencies: `drv_scsi_fw_funcs.h`, `qedf_hsi.h`, and QED interface headers. The struct exposes both generic transport parameters and output pointers (`context`, `sqe`) that must already be allocated by the caller.
- Integration role: defines the boundary between higher-level QEDF command logic and the low-level firmware-context builders implemented in `drv_fcoe_fw_funcs.c`.
- Risks: parameter semantics are mostly documented in comments, not enforced in types; `task_type`, buffer sizes, and RSS/cid/itid values must already be coherent when passed in.
- Study notes: read this with the `.c` file to understand which fields are caller-owned inputs versus populated outputs; it is effectively a mini-API for firmware task construction.

## `sources/bpf-next/drivers/scsi/qedf/drv_scsi_fw_funcs.c`
- Purpose: small utility layer for SCSI scatter-gather firmware context setup shared by QEDF firmware task builders.
- Important symbols/config: `SCSI_NUM_SGES_IN_CACHE`, `scsi_is_slow_sgl()`, and `init_scsi_sgl_context()`.
- Dependencies: structures from `drv_scsi_fw_funcs.h` and QED storage common headers. The implementation assumes hardware supports both an external SGL address and a small cached in-context SGE array.
- Integration role: centralizes the generic SGL marshalling that `drv_fcoe_fw_funcs.c` reuses for multiple task types, keeping that file focused on FCoE-specific context fields.
- Risks: there is no explicit bounds or NULL checking; only the first four SGEs are copied into cached context, so callers must rely on firmware to chase the full external SGL correctly.
- Study notes: this is the simplest place to understand QEDF’s SGL model before reading the larger FCoE context builders.

## `sources/bpf-next/drivers/scsi/qedf/drv_scsi_fw_funcs.h`
- Purpose: shared declarations for SCSI firmware-helper data structures used by QEDF.
- Important symbols/config: `struct scsi_sgl_task_params`, `struct scsi_dif_task_params`, `struct scsi_initiator_cmd_params`, and prototypes for `scsi_is_slow_sgl()` / `init_scsi_sgl_context()`.
- Dependencies: QED HSI/common storage headers define the low-level `scsi_sge`, `scsi_sgl_params`, `scsi_cached_sges`, and `regpair` types consumed here.
- Integration role: supplies the normalized input format that higher-level QEDF code passes into both generic SGL setup and FCoE-specific task initialization.
- Risks: many booleans encode subtle DIF/offload behavior with no helper-side validation visible here; misuse would silently produce bad firmware context rather than obvious C-level failures.
- Study notes: most of the interesting ABI surface is in the struct field meanings, especially `small_mid_sge` and the DIF flags, which hint at capabilities used elsewhere in QEDF not shown in this subset.
