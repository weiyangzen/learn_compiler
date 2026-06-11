## `sources/bpf-next/drivers/scsi/qla2xxx/qla_nx.h`
Purpose: hardware description header for QLA82xx/ISP8021-style NX adapters. It defines CRB/window address maps, firmware/Phantom handshake values, flash layout constants, interrupt register mappings, device state values, queue/register structs, and minidump template/layout types consumed by the driver.

Important symbols/configuration:
- Firmware bring-up and handshake: `PHAN_INITIALIZE_*`, `CRB_CMDPEG_STATE`, `CRB_RCVPEG_STATE`, `BOOT_LOADER_DIMM_STATUS`, `CRB_TEMP_STATE`.
- CRB topology: hub/agent IDs (`QLA82XX_HW_H*_CH_HUB_ADR`, `*_CRB_AGT_ADR`), PCI window selectors (`QLA82XX_HW_PX_MAP_CRB_*`), and derived CRB base macros (`QLA82XX_CRB_*`, `QLA82XX_PCI_CRB_WINDOW()`).
- Memory/register spaces: `QLA82XX_ADDR_*`, `QLA82XX_PCI_*`, `MIU_TEST_AGT_*`, `QLA82XX_CAM_RAM()` and CAM RAM mailbox/heartbeat/device-state addresses.
- IDC/device coexistence: `QLA82XX_CRB_DRV_ACTIVE`, `QLA82XX_CRB_DEV_STATE`, `QLA82XX_CRB_DRV_STATE`, `QLA82XX_IDC_VERSION`, `enum { QLA8XXX_DEV_* }`.
- Interrupt ABI: `PCIX_TARGET_*`, `PCIX_MSI_F*`, `ISR_*` wrappers, `struct qla82xx_legacy_intr_set`, `QLA82XX_LEGACY_INTR_CONFIG`.
- Flash/minidump/on-card ABI: ROM image constants, `struct qla82xx_uri_*`, `struct device_reg_82xx`, `struct fcp_cmnd`, DSD helpers, and packed minidump entry structs like `struct qla82xx_md_template_hdr`.

Dependencies:
- Includes `<scsi/scsi.h>` for `struct scsi_lun`.
- Expects kernel types/macros from other driver headers: `__le*`, `dma_addr_t`, `list_head`, `BIT_*`, and many CRB symbols referenced but not declared in this excerpt.
- `extern const int MD_MIU_TEST_AGT_RDDATA[4];` is defined elsewhere and used by minidump/memory-read code.

Integration role:
- This is the low-level contract between driver code and NX hardware/firmware. `qla_nx2.c` and sibling source files rely on these macros and packed layouts for MMIO, indirect CRB access, reset coordination, queue/register overlay, flash operations, and minidump decoding.

Risks:
- The excerpt shows unresolved visible references such as `QLA82XX_HW_SS_CRB_AGT_ADR`, `QLA82XX_HW_PX_MAP_CRB_SS`, and `QLA82XX_HW_PX_MAP_CRB_CAS`; they may exist elsewhere, but within this view they are a maintenance hazard.
- `QLA82XX_CRB_PEG_MD_3` is defined twice identically.
- This header is macro-dense and encodes hardwired register numbers; silent misuse is easy and type safety is minimal.
- Packed on-flash/template structures are ABI-sensitive; field/order changes would break firmware dump parsing.

Study notes:
- Read in layers: handshake/device state, CRB windowing, flash/register access, then minidump structs.
- The `QLA82XX_HW_PX_MAP_CRB_*` to `QLA82XX_CRB_*` mapping is the key bridge from logical block names to PCI MMIO windows.
- `struct device_reg_82xx` is the important host-visible register overlay for mailbox/interrupt flow.

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_nx2.c`
Purpose: implementation for ISP8044/NX2 device management. It covers direct/indirect register access, IDC/flash locking, flash read-write, firmware restart/bootstrap, reset-template execution, watchdog/health checks, interrupt handling, and minidump collection.

Important symbols/configuration:
- Basic MMIO helpers: `qla8044_rd_reg()`, `qla8044_wr_reg()`, `qla8044_rd_direct()`, `qla8044_wr_direct()`, indirect-window access via `qla8044_set_win_base()`, `qla8044_rd_reg_indirect()`, `qla8044_wr_reg_indirect()`.
- IDC coordination: `qla8044_idc_lock()`, `qla8044_idc_unlock()`, `qla8044_lock_recovery()`, plus device-state handlers around `QLA8XXX_DEV_*`.
- Reset sequencing: `qla8044_process_reset_template()` dispatches `OPCODE_*` entries to helpers like `qla8044_write_list()`, `qla8044_poll_list()`, `qla8044_read_modify_write()`, then higher-level `qla8044_process_{stop,init,start}_seq()`.
- Firmware/bootstrap: `qla8044_restart()`, `qla8044_start_firmware()`, `qla8044_device_bootstrap()`, `qla8044_check_cmd_peg_status()`.
- Watchdog/health: `qla8044_check_temp()`, `qla8044_check_fw_alive()`, `qla8044_watchdog()`.
- Minidump pipeline: many `qla8044_minidump_process_*()` handlers plus `qla8044_collect_md_data()`.
- Flash programming: `qla8044_read_flash_data()`, `qla8044_write_optrom_data()`, erase/unprotect/protect helpers, buffer-mode vs dword-mode write fallback.
- Interrupt path: `qla8044_intr_handler()` validates legacy interrupt ownership, drains mailbox/async/response queue events, and acknowledges `host_int`.

Dependencies:
- Linux kernel APIs: `readl/writel`, `vmalloc/vfree`, `dma_alloc_coherent`, `msleep/mdelay/udelay/usleep_range`, `jiffies`, `spin_lock_irqsave`, `write_lock_irqsave`, SCSI request block/unblock helpers.
- Driver globals and callbacks from `qla_def.h`/`qla_gbl.h`: logging (`ql_log`, `ql_dbg`), constants like `QLA_SUCCESS`, mailbox/response handlers, `ha->isp_ops`, DPC flags, reset ownership helpers, and template/checksum helpers not shown here.
- Structural dependency on data/macros from `qla_nx.h` and `qla_nx2.h`.

Integration role:
- This is the operational core for 8044 management inside `qla2xxx`: it mediates between firmware state in shared CRB registers, kernel SCSI lifecycle, flash/NVRAM access, ISR/DPC paths, and diagnostic dump capture.
- It also acts as the consumer for on-flash reset/minidump templates defined in the headers, so firmware images and driver code are tightly coupled.

Risks:
- `qla8044_reset_seq_checksum_test()` appears inconsistent with its comment: it returns success when `~sum` is nonzero, which means failure only when the folded sum is `0xFFFF`; that looks inverted relative to “checksum of 0 indicates a valid template.”
- `qla8044_poll_list()` calls `qla8044_poll_reg()` with `delay == 0` in one branch; `qla8044_poll_reg()` derives `retries = duration/10`, so the loop behavior becomes edge-casey and easy to misread.
- Several helpers ignore read/write return values after issuing indirect accesses, especially in reset/minidump flows; failures can degrade into partial recovery or partial dumps.
- Concurrency is delicate: IDC lock, flash lock, `hardware_lock`, and `hw_lock` are all used for different domains. Wrong calling context would deadlock or corrupt device state.
- Minidump capture trusts packed template contents heavily; malformed template data can drive arbitrary register sequences and buffer accounting.

Study notes:
- Follow the high-level state machine first: `qla8044_device_state_handler()` -> bootstrap/reset/quiescent paths.
- Then study the reset-template interpreter and minidump interpreter as two separate “firmware-driven bytecode engines.”
- The ISR path is comparatively small; most complexity lives in recovery, flash, and dump logic.

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_nx2.h`
Purpose: ISP8044-specific companion header. It supplies register constants, IDC/flash/reset-template/minidump structures, helper macros, and numeric protocol details used by `qla_nx2.c`.

Important symbols/configuration:
- IDC/lock recovery policy: `QSNT_ACK_TOV`, `INTENT_TO_RECOVER`, `PROCEED_TO_RECOVER`, `IDC_LOCK_RECOVERY_*`, `QLA8044_DRV_LOCK_TIMEOUT`, `QLA8044_DRV_LOCK_MSLEEP`.
- Memory/test-agent helpers: `MD_MIU_TEST_AGT_WRDATA_*`, `MIU_TA_CTL_*`, address-space constants, and `addr_in_range()`.
- Direct/indirect register map: `QLA8044_FLASH_*`, `QLA8044_DRV_LOCK*`, `QLA8044_CRB_*`, `QLA8044_WILDCARD`, `QLA8044_BOOTLOADER_*`, `QLA8044_FW_IMAGE_VALID`, `QLA8044_ASIC_TEMP`.
- Reset-template ABI: `struct qla8044_reset_template_hdr`, `struct qla8044_reset_entry_hdr`, `struct qla8044_poll`, `struct qla8044_rmw`, `struct qla8044_reset_template`, and `OPCODE_*`.
- Minidump ABI: `struct qla8044_minidump_entry_*`, `struct qla8044_minidump_template_hdr`, and pex-DMA descriptor `struct qla8044_pex_dma_descriptor`.
- Register index enum `enum qla_regs` drives the compact direct-access table in `qla_nx2.c`.

Dependencies:
- Uses kernel integer/boolean types and `__packed`.
- Reuses MIU control bits and device-state meanings from `qla_nx.h`.
- Designed specifically for the `qla8044_*` implementation in `qla_nx2.c`; many structures are serialized formats coming from flash or firmware templates.

Integration role:
- This header is the 8044-specific ABI layer. It lets `qla_nx2.c` treat reset templates, flash layouts, minidump entries, and indirect CRB registers as structured data rather than raw offsets.

Risks:
- Many numeric constants are firmware-coupled magic values; incorrect edits would break reset or flash programming in non-obvious ways.
- Packed structs represent persistent/template formats, so padding/order changes are unsafe.
- Some fields are bit-packed and lightly documented, especially pex-DMA and minidump entry variants; parser/writer code must stay exactly aligned.

Study notes:
- Pair each struct here with its consumer in `qla_nx2.c`; the header alone is mostly an ABI catalog.
- The most important mental split is: IDC/flash control constants, reset-template format, then minidump format.
- `enum qla_regs` plus `qla8044_reg_tbl[]` is the direct-register fast path; most other addresses use indirect windowed access.
