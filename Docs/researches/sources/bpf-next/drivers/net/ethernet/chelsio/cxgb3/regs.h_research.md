# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/regs.h

Source group: `group-002430-2b840a6f6ff1`
Grouped report: `Docs/researches/groups/group-002430-2b840a6f6ff1_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/regs.h`
- Purpose: generated-style register map and bitfield macro header for the T3 ASIC blocks: SGE, PCI/PCIe, MC7, CIM, TP, ULP, PM, MPS, CPL switch, PL interrupt routing, MC5, and XGMAC.
- Important symbols/configuration: address macros (`A_*`) identify MMIO offsets; bitfield helpers (`S_*`, `M_*`, `V_*`, `G_*`, `F_*`) encode shifts, masks, field writes, getters, and one-bit flags. Examples heavily used in this subset include `A_SG_KDOORBELL`, `A_TP_RSS_CONFIG`, `A_TP_INT_*`, `A_MC5_DB_*`, `A_XGM_*`, and `A_PL_INT_*`.
- Integration role: this is the hardware ABI for almost every source file in the subset. `cxgb3_main.c` uses it for queue setup, interrupts, TP/VLAN/RSS control, XGM link handling, and firmware-related hardware state; `mc5.c` uses the MC5 register block; `cxgb3_offload.c` uses ULP/RDMA/iSCSI offsets.
- Binary/tooling relevance: these macros define exact register layout and field semantics, so they are the authoritative source for MMIO programming and any trace/register dump tooling. `get_regs()` in `cxgb3_main.c` effectively serializes selected ranges from this map.
- Risks: no type safety, extensive macro namespace, and many blocks sharing overlapping offsets under different base assumptions. Misusing `V_*`/`F_*` helpers or mixing PCI/PCIe variants would cause hard-to-diagnose hardware faults.
- Study notes: read by subsystem rather than linearly. Start with the blocks referenced from the code you are studying: `SGE`, `TP`, `MC5`, `XGM`, and `PL/PCIe`.
