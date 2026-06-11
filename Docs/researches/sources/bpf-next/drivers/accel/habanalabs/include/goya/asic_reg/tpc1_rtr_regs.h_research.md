# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_rtr_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_rtr_regs.h`
Purpose: auto-generated MMIO addresses for `TPC1_RTR`, labeled `TPC_RTR`, a fuller router/interconnect block than the earlier `NRTR` file.

Important symbols/configuration: it splits arbitration by bandwidth class and traffic type: HBW/LBW, RD_RQ/RD_RS/WR_RQ/WR_RS, each with directional arbitration registers; debug arbitration and max-credit registers exist separately; split-transaction, range-filter, regulator, and scramble sections mirror the shape seen in `TPC0_NRTR`; there are 8 HBW and 16 LBW range entries.

Dependencies/integration role: raw address map for per-TPC routing/fabric configuration. A masks companion is not in this subset, so field semantics must come from other headers.

Risks: this block has many near-identical directional/traffic-class registers, so programming the wrong lane or traffic type is easy; absence of masks here increases reliance on external documentation; routing and ordering misconfiguration can produce subtle data-path bugs rather than immediate faults.

Study notes: compared with `NRTR`, this file exposes a more decomposed router model with separate registers per traffic class instead of packed shared credit/arbitration fields.
