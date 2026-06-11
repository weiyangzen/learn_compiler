# Research: sources/bpf-next/drivers/pmdomain/mediatek/mtk-mfg-pmdomain.c

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mtk-mfg-pmdomain.c`
Purpose: specialized PM domain driver for MediaTek MFlexGraphics/GPUEB-controlled GPUs, exporting a genpd, OPP-backed performance states, clocks, and an nvmem view of shared firmware data.

Important symbols/configuration: `struct mtk_mfg`, firmware ABI enums/structs (`mtk_mfg_ipi_cmd`, `mtk_mfg_ipi_msg`, `mtk_mfg_opp_entry`), shared-memory register map `GF_REG_*`, mailbox setup in `mtk_mfg_init_mbox()`, variant hook `mtk_mfg_mt8196_variant`, genpd callbacks `mtk_mfg_power_on/off` and `mtk_mfg_set_performance`.

Dependencies: mailbox channels `"gpufreq"` and `"sleep"`, reserved memory, regulators, clocks, GPUEB firmware shared-memory ABI, dynamic OPP framework, clock provider framework, nvmem provider framework, OF compatible `"mediatek,mt8196-gpufreq"`.

Integration role: bridges Linux genpd/devfreq-style consumers to firmware-managed GPU DVFS and power control, while also publishing `gpu-core`/`gpu-stack` clocks and a `shader-present` nvmem cell.

Risks/study notes: `mtk_mfg_send_ipi()` waits on a completion that is never reinitialized before subsequent sends, so later messages may observe stale completion state. `mtk_mfg_init_nvmem_provider()` sets `config.size = 4` even though reads are done from a larger shared region and a cell is added at offset `GF_REG_SHADER_PRESENT`; that looks inconsistent. The function comment for `mtk_mfg_send_ipi()` says the response pointer is assigned back to `@msg`, but the local reassignment does not escape the function. OPP ingestion trusts firmware tables but guards only count and zero-entry checks.
