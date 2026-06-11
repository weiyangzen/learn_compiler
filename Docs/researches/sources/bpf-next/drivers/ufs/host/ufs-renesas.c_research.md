# Research: sources/bpf-next/drivers/ufs/host/ufs-renesas.c

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-renesas.c`
- Purpose: Renesas UFS platform variant driver with a large vendor-defined initialization sequence, optional firmware-assisted PHY programming, and SoC-revision fallback paths.
- Important symbols/config: `struct ufs_renesas_priv` stores firmware, calibration bytes, and one-time init state; `UFS_RENESAS_FIRMWARE_NAME` names the external firmware blob; `ufs_renesas_r8a779f0_pre_init()` and `_es10_pre_init()` are the two major PHY init flows.
- Dependencies: `ufshcd_pltfrm`, runtime PM, firmware loader, nvmem calibration cell, SoC revision matching, and many raw register writes/polls via `ufshcd_readl/writel`.
- Integration role: `ufs_renesas_init()` chooses between firmware+calibration flow and ES1.0 fallback, then `ufs_renesas_hce_enable_notify()` runs the pre-init exactly once before HCE.
- Risks: initialization is dominated by opaque magic values and indirect register protocols; fallback logic tolerates missing firmware/calibration by silently using older init; runtime PM is tied into clock setup in a minimal way.
- Study notes: treat the many `write_*_poll()` helpers as a private command language for the controller/PHY. The interesting control flow is `ufs_renesas_init()` plus `ufs_renesas_hce_enable_notify()`.
