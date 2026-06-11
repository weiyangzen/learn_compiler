# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_lt_phy_regs.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_lt_phy_regs.h`
Purpose: LT PHY register definitions, timing constants, message-bus/VDR offsets, per-port buffer/status helpers, and PLL internal register addresses. Important symbols: timeout/latency macros, `LT_PHY_VDR_*`, `LT_PHY_RATE_UPDATE`, `XE3PLPD_PORT_BUF_CTL5`, P2M/P2P status registers, and `PLL_*_ADDR` plus `PLL_REG_ADDR()`. Integration role: hardware ABI for `intel_lt_phy.c`. Study note: register definitions mix MMIO and PHY-mailbox address spaces; code using them must distinguish committed mailbox writes from direct MMIO.
