# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_nx2.h

Source group: `group-003265-fbc003da9760`
Grouped report: `Docs/researches/groups/group-003265-fbc003da9760_research.md`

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
