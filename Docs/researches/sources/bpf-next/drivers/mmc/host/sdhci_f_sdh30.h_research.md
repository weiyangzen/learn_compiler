# Research: sources/bpf-next/drivers/mmc/host/sdhci_f_sdh30.h

Source group: `group-002326-0d0d3f69ac2e`
Grouped report: `Docs/researches/groups/group-002326-0d0d3f69ac2e_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci_f_sdh30.h`
- Purpose: vendor register offsets and bit definitions for F_SDH30-specific extensions used by `sdhci_f_sdh30.c`.
- Important symbols: AHB configuration (`F_SDH30_AHB_CONFIG` and burst/endian bits), tuning (`F_SDH30_TUNING_SETTING`, `F_SDH30_CMD_CHK_DIS`), voltage-switch IO control (`F_SDH30_IO_CONTROL2`, `F_SDH30_CRES_O_DN`, `F_SDH30_MSEL_O_1_8`), vendor ESD control (`F_SDH30_EMMC_RST`, `F_SDH30_CMD_DAT_DELAY`, `F_SDH30_EMMC_HS200`), and forced card-insert test bit.
- Dependencies: basic `BIT()` macro definitions from kernel headers included indirectly by the `.c` file.
- Integration role: pure hardware-description header; it is the bridge between abstract platform callbacks and concrete vendor registers.
- Risks: none in isolation, but all constants are effectively hardware ABI. Wrong offsets or bit semantics would break voltage switch, reset, and mode enable flows.
- Study notes: read this together with `sdhci_f_sdh30_soft_voltage_switch()` and `sdhci_f_sdh30_reset()` to understand which sideband knobs the platform driver actually exercises.
