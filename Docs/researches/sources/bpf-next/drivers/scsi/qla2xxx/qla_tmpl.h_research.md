# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_tmpl.h

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_tmpl.h`
- Purpose: defines the binary format for QLA27xx firmware dump templates and per-entry payloads interpreted by `qla_tmpl.c`.
- Important symbols/config: `struct qla27xx_fwdt_template`, `struct qla27xx_fwdt_entry`; `TEMPLATE_TYPE_FWDUMP`; entry type constants `ENTRY_TYPE_*`; queue/buffer/ram-area subtype constants; `DRIVER_FLAG_SKIP_ENTRY`.
- Dependencies: uses `struct device_reg_24xx` via `IOBASE_ADDR`, Linux packed/endian types, and assumes consumers know the union member corresponding to each entry type.
- Integration role: this is effectively an on-disk/on-flash schema for firmware dump recipes. `qla_tmpl.c` interprets these entries and may write back fields like queue counts or buffer sizes into the copied template.
- Risks: flexible-array entry `t275.buffer[]` requires exact size accounting; all sizes and offsets are little-endian and trusted heavily by the executor after checksum/header validation.
- Study notes: map each `ENTRY_TYPE_*` constant here to the matching `qla27xx_fwdt_entry_t*()` function in `qla_tmpl.c`.
