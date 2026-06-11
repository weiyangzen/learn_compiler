# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_reg_addr.h

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_reg_addr.h`
- Purpose: central register-address and bitfield definition header for QED hardware blocks.
- Important symbols/configuration: thousands of `#define`s for block base addresses, debug windows, PTP registers, parser/search registers, doorbell/DORQ controls, DMAE, IGU, QM, PRS, NIG, memory maps, and bitfield masks/shifts.
- Dependencies: consumed throughout the driver by low-level register read/write paths; no logic here, but the numeric constants are part of the hardware ABI.
- Integration role: foundational hardware binding layer. Files in this group visibly depend on its PTP, parser, DORQ, shared-memory, and CNQ-related register definitions.
- Risks: this header is ABI-critical and mostly untyped macros, so wrong macro selection or chip-family mismatch would silently program the wrong register. Duplicate-looking names for similar blocks/revisions are intentional but easy to misuse.
- Study notes: for this subset, the most relevant clusters are PTP (`NIG_REG_*PTP*`, `NIG_REG_TSGEN_*`), RDMA/parser (`PRS_REG_SEARCH_ROCE`, `PRS_REG_LIGHT_L2_ETHERTYPE_EN`, `DORQ_REG_PF_DPM_ENABLE`), and MCP/shared-memory support.
