# Research: sources/bpf-next/drivers/mmc/host/dw_mmc-exynos.h

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/dw_mmc-exynos.h`
- Purpose: Exynos-specific register offsets and bitfield helpers for DW MSHC timing, HS400, and SMU/security features.
- Important symbols/config: `SDMMC_CLKSEL/CLKSEL64`, HS400 register offsets, `SDMMC_CLKSEL_*` macros, DQS delay helpers, SMU register offsets and control bits, fixed CIU dividers, and `EXYNOS_CCLKIN_MIN`.
- Dependencies: included only by Exynos extension code; no runtime behavior itself.
- Integration role: defines the hardware ABI used by `dw_mmc-exynos.c`.
- Risks: timing macros directly shape register encodings; any misuse in callers affects clock/sample/drive setup and security region configuration.
- Study notes: the split between `CLKSEL` and `CLKSEL64` is central to how newer SoCs are handled in the C file.
