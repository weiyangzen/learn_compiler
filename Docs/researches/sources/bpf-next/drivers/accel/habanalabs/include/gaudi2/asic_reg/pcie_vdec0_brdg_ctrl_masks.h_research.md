# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_masks.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_masks.h`
Purpose: field-mask header for the PCIe VDEC bridge-control block, giving semantic meaning to the raw bridge registers.

Important symbols/configuration: masks for clock gating and idle detection; graceful stop; very large `CAUSE_INTR` bitmap covering MSI-X/APB/decoder/LBW/HBW/AXI-violation/SPI events; masks for HBW/LBW AXI violation causes and clear bits; GIC interrupt masks; PROT/AXSIZE legality configuration; per-flow interrupt mask, APB write target/data, completion-queue HBW address, MSI-X LBW address/data, wait counters and stats for VCD/L2C/NRM/ABNRM paths; AXI split configuration and error ID; hardware event, termination response, and last-violating-address reporting.

Dependencies: pairs with `pcie_vdec0_brdg_ctrl_regs.h`. Several fields correspond conceptually to the AXUSER blocks and decoder command block.

Integration role: makes the bridge block programmable for interrupt routing, protocol enforcement, AXI split behavior, statistics, graceful shutdown, and fault capture.

Risks: this is a security and reliability hotspot. Many fields control protocol legality and error masking; careless masking can hide violations. Per-flow wait/stat counters indicate performance tuning knobs that may affect latency.

Study notes: the most important clusters are `CAUSE_INTR`, `*_AXI_VIOL_*`, per-flow `*_MSIX_*` programming, and `AXI_SPLIT_CFG`. This file explains what the bridge actually does far better than the raw address map.
