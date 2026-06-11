# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_axuser_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_axuser_regs.h`
- Purpose: auto-generated MMIO address map for the `DCORE0_TPC0_CFG_AXUSER` block, which programs AXI `AXUSER` sideband attributes for TPC0 configuration traffic.
- Important symbols: `HB_*` registers cover high-bandwidth attributes such as `HB_ASID`, `HB_MMU_BP`, `HB_STRONG_ORDER`, `HB_NO_SNOOP`, `HB_QOS`, and read/write override pairs; `LB_*` covers low-bandwidth coordination/lock/override; `E2E_COORD` suggests end-to-end routing metadata.
- Dependencies/integration: meant to be included by Gaudi2 driver code that performs raw MMIO writes; semantically pairs with other TPC config/QM register maps and any external bitfield definitions for AXUSER programming.
- Risks/study notes: no field masks are provided here, only register addresses; write ordering matters for split override low/high registers; this is duplicated hardware-template output, so compare carefully against sibling AXUSER blocks rather than editing locally.
