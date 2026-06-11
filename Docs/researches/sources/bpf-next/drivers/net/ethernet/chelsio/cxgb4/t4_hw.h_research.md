# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_hw.h

Source group: `group-002437-272e10c7145f`
Grouped report: `Docs/researches/groups/group-002437-272e10c7145f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_hw.h`
- Purpose: common hardware-facing constants for the Chelsio T4/T5/T6 family: queue/table sizes, EEPROM/flash layout, mailbox ownership, SGE queue semantics, PCIe memory windows, and small descriptor structs.
- Important symbols/configuration: `NCHAN`, `RSS_NENTRIES`/`T6_RSS_NENTRIES`, `MBOX_LEN`, `TRACE_LEN`, `enum ctxt_type`, `enum pcie_memwin`, `struct sge_qstat`, `struct rsp_ctrl`, response parsing macros (`RSPD_*`), interrupt deferral macros (`QINTR_*`), flash section map (`FLASH_*`), SGE timestamp extraction, and SFP/I2C constants (`I2C_DEV_ADDR_*`, `SFP_DIAG_*`).
- Dependencies: only includes `<linux/types.h>`, but uses kernel-style endian types and `BIT(...)` near the end, so practical use assumes broader kernel header context.
- Integration role: this is the low-level shared contract for queue sizing, flash/NVM partitioning, response descriptor decoding, and transceiver EEPROM access; other cxgb4 code will pair these values with MMIO/register access and CPL message layouts.
- Risks: many constants are ASIC-generation specific (`T6_*` alongside generic values); using the wrong one can mis-size RSS tables or PM stats. The flash partition map is hard-coded and assumes a standard layout. Bitfield helper macros are untyped and easy to misuse.
- Study notes: read this together with `t4_regs.h` and `t4_msg.h`; `t4_hw.h` gives “what exists” and “how big it is,” while the others define how to drive it.
