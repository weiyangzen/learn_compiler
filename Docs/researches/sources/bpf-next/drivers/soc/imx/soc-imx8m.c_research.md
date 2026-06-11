# Research: sources/bpf-next/drivers/soc/imx/soc-imx8m.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/imx/soc-imx8m.c`
- Purpose: i.MX8M-family SoC identification driver that reads OCOTP/anatop/ATF data, registers a `soc_device`, and optionally spawns an `imx-cpufreq-dt` platform device.
- Important symbols/config: per-SoC descriptor `struct imx8_soc_data`; revision helpers `imx8mq_soc_revision()`, `imx8mm_soc_revision()`; UID helpers including 128-bit handling for i.MX8MP; init path `imx8_soc_init()` only on matching machine compatibles.
- Dependencies/integration: uses DT machine matching, platform self-registration, OCOTP clock enable/disable, SMCCC SIP call `IMX_SIP_GET_SOC_INFO`, and `soc_device_register()`.
- Risks/study notes: `imx8mp_soc_uid()` writes two 64-bit values through a `u64 *` parameter even though the callback type looks like `u64 *socuid`; call sites pass a two-element array, so it works locally but is an unusual API shape. Resource prep/unprep is explicit and must stay paired on all error paths.
