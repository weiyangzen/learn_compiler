# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos5260.h

Source group: `group-001173-67bc924955f3`
Grouped report: `Docs/researches/groups/group-001173-67bc924955f3_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5260.h`
Purpose: register map header for all Exynos5260 CMUs referenced by `clk-exynos5260.c`.

Important symbols/configuration:
- Defines per-domain `MUX_SEL_*`, `MUX_ENABLE_*`, `MUX_STAT_*`, `DIV_*`, `EN_*`, PLL control, and assorted special-purpose registers.
- Organized by CMU block comments: `AUD`, `DISP`, `EGL`, `FSYS`, `G2D`, `G3D`, `GSCL`, `ISP`, `KFC`, `MFC`, `MIF`, `PERI`, `TOP`.

Dependencies:
- Included by `clk-exynos5260.c`; values are consumed directly by Samsung CCF table macros.

Integration role:
- Acts as the hardware ABI for the Exynos5260 clock driver.
- The `*_clk_regs` save lists in the `.c` file are built from these offsets.

Risks:
- Any offset mistake corrupts MMIO programming across the whole CMU.
- Similar naming across domains (`MUX_SEL_*`, `EN_IP_*`) makes copy/paste errors plausible.
- Some names encode typos from hardware/manual conventions, e.g. `EN_IP_MIF_SECURE_INTEMEM`; callers must use the exact macro.

Study notes:
- This header is most useful when cross-checking which domain owns a given register referenced in `clk-exynos5260.c`.
- The presence of `MUX_ENABLE`, `MUX_STAT`, and `DIV_STAT` registers shows the hardware supports handshake/status paths even if the visible code mostly programs select/div registers.
