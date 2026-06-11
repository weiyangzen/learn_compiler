# Research: sources/bpf-next/drivers/mmc/host/dw_mmc-exynos.c

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/dw_mmc-exynos.c`
- Purpose: Samsung/Exynos/ARTPEC8 specialization for DW MSHC, covering clock/timing programming, HS400 support, tuning, SMU setup, runtime PM quirks, and DT parsing.
- Important symbols/config: `enum dw_mci_exynos_type`, `struct dw_mci_exynos_priv_data`, `dw_mci_exynos_priv_init()`, `dw_mci_exynos_set_ios()`, `dw_mci_exynos_execute_tuning()`, `dw_mci_exynos_prepare_hs400_tuning()`, `dw_mci_exynos_set_data_timeout()` and `dw_mci_exynos_get_drto_clks()` for ARTPEC8.
- Dependencies: core DW MMC hooks (`struct dw_mci_drv_data`), SoC-specific registers/macros from `dw_mmc-exynos.h`, device-tree timing properties, runtime PM, clock framework.
- Integration role: supplies a rich `drv_data` profile consumed by generic DW core. It overrides timing, tuning, timeout encoding, and runtime resume behavior for multiple SoC families.
- Risks: logic branches heavily by `ctrl_type`; wrong compatible or DT timing properties would break sampling/drive setup. Tuning heuristic packs candidates into 8 bits and selects best sample by rotating bitmasks; correctness depends on controller sample semantics.
- Study notes: there are two conceptual clusters: security/HS400 register setup in init/resume paths, and clock-sample tuning. ARTPEC8 shares much of Exynos logic but swaps in extended timeout handling.
