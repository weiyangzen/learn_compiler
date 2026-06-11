# Research: sources/bpf-next/drivers/mfd/sec-acpm.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/sec-acpm.c`
- Purpose: ACPM-backed MFD transport for Samsung S2MPG10/S2MPG11 PMICs, using Samsung firmware protocol instead of direct I2C.
- Important symbols/config:
  - `struct sec_pmic_acpm_platform_data` selects per-chip regmap configs and ACPM channel metadata.
  - The file defines multiple regmap access tables/configs for `common`, `pmic`, `rtc`, and `meter` address spaces, with explicit readable/writable/volatile/precious ranges.
  - `sec_pmic_acpm_regmap_bus` implements regmap bus ops on top of `acpm->ops.pmic_ops.{bulk_read,bulk_write,update_reg}`.
- Dependencies/integration:
  - Probe gets an `acpm_handle` from the parent node, creates several named regmaps, then calls shared `sec_pmic_probe()` with the PMIC regmap.
  - `regmap_attach_dev()` is used selectively so named regmaps can be found later by child code (`common`, `rtc`, `meter`).
  - Shutdown delegates to `sec_pmic_shutdown()`, PM hooks reuse `sec_pmic_pm_ops`.
- Risks:
  - Bus layer only supports 8-bit register addresses and up to 8 bytes bulk I/O.
  - Correct child behavior depends on matching the named regmaps expected by `sec-irq.c` and child drivers.
- Study notes: This file is mostly transport glue plus very detailed register-cache policy for ACPM-visible sub-blocks.
