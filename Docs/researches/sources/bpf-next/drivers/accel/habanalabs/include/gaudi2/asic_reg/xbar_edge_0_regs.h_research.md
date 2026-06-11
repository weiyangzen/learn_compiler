# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/xbar_edge_0_regs.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/xbar_edge_0_regs.h`
Purpose: address map for one Gaudi2 crossbar instance, `XBAR_EDGE_0`.

Important symbols/configuration: repeated `LBW_*_BASE_ADDR` / `ADDR_MASK` and `DBG_*_BASE_ADDR` / `ADDR_MASK` pairs define routing windows for HIF, HMMU, EDMA, HBM, and XBAR destinations. Later registers configure EMEM bit locations, HIF channel placement, arbitration weights, MMU PC-index mapping, HBM user-response overrides, read/write rate limiters (`RL_RD_*`, `RL_WR_*`), end-to-end credits, upscale/down-conversion controls, and LFSR configuration.

Dependencies: structurally mirrored by `xbar_mid_0_regs.h`; engine counts in `gaudi2.h` explain some endpoint multiplicity, but this file itself is purely one-instance register mapping.

Integration role: this is the low-level routing and traffic-shaping surface for a crossbar slice. It likely determines how local-bus and debug accesses are decoded and how bandwidth/credit policies are enforced.

Risks: base/mask pairs are fundamental address-decoder settings; wrong programming can black-hole or misroute traffic. Separate LBW and DBG windows imply independent paths that must stay coherent in tooling/firmware.

Study notes: compare this file against `xbar_mid_0_regs.h` to identify which XBAR programming is templated across instances versus instance-specific only by base address.
