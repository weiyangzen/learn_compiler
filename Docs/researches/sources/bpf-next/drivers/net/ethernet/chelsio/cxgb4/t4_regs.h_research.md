# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_regs.h

Source group: `group-002437-272e10c7145f`
Grouped report: `Docs/researches/groups/group-002437-272e10c7145f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_regs.h`
- Purpose: master MMIO register map and bitfield definitions for cxgb4 hardware blocks: SGE, PCIe, memory controllers, CIM, TP, MPS, ULP, SF, PL, LE, port MAC/XGMAC, and related debug/stat units.
- Important symbols/configuration: base/stride helpers (`PF_REG`, `PORT_REG`, `MC_REG`, `EDC_REG`, `T5_PORT_REG`), module register addresses (`SGE_*_A`, `PCIE_*_A`, `TP_*_A`, `MPS_*_A`, etc.), and a very large set of `*_S`, `*_M`, `*_V`, `*_G`, `*_F` macros for encoding/decoding fields.
- Dependencies: none directly included; this is a pure preprocessor register description layer meant to be consumed by driver MMIO helpers elsewhere.
- Integration role: foundational hardware ABI for all register programming, interrupt handling, debug capture, statistics collection, mailbox access, RSS configuration, memory sizing, filter programming, and tracing.
- Risks: the file is dense and easy to misuse. T4/T5/T6 variants are interleaved, so choosing the wrong field width/shift is a real hazard. There are visible duplicate/repeated definitions (`SGE_DOORBELL_CONTROL_A`, `SGE_CTXT_CMD_A`, `ENABLE_DROP_*`, `HP_INT_THRESH_*`, `DATALKPTYPE_*`, `NUM_MPS_CLS_SRAM_L_INSTANCES`), which increases ambiguity during maintenance.
- Study notes: organize it mentally by hardware block, not by file order. The recurring convention is address macro `*_A`, shift/mask/value/get macros for each field, and base+stride helpers for replicated register banks.
