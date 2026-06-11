# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_mdss.c

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_mdss.c`
- Purpose: platform driver for the top-level Qualcomm MDSS display block, handling clock/interconnect enablement, chained interrupt demux, UBWC decoder programming, runtime PM, reset, and child-device population.
- Important symbols: `struct msm_mdss` holds MDSS MMIO, clocks, interconnect paths, IRQ domain, UBWC config, and mode flags; `_msm_mdss_irq_domain_add()` creates a 32-entry linear IRQ domain; `msm_mdss_irq()` demultiplexes top-level interrupt status bits into child IRQs.
- Bandwidth/power path: `msm_mdss_enable()` raises minimum interconnect bandwidth before enabling clocks, optionally programs UBWC decoder registers based on SoC-specific config, and `msm_mdss_disable()` unwinds bandwidth and clocks.
- UBWC setup: multiple helpers program different decoder generations (`_20`, `_30`, `_40`, `_50`) from `qcom_ubwc_cfg_data`.
- Probe flow: reset block, map MMIO, parse ICC paths and clocks, install chained IRQ handler/domain, enable runtime PM, then populate child devices from DT.
- Config data: `of_device_id mdss_dt_match` maps compatibles to `reg_bus_bw` presets; MDP5 uses a special limited clock list.
- Risks/study notes: top-level IRQ masking only updates an in-memory bitmask here, so actual child masking behavior depends on child handlers/register programming; UBWC setup is hardcoded and version-sensitive.
