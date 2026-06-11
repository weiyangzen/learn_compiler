# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_nx.h

Source group: `group-003265-fbc003da9760`
Grouped report: `Docs/researches/groups/group-003265-fbc003da9760_research.md`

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
