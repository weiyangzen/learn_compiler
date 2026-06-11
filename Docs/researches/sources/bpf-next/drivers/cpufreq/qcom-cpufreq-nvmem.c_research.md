# Research: sources/bpf-next/drivers/cpufreq/qcom-cpufreq-nvmem.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/qcom-cpufreq-nvmem.c`
- Purpose: Qualcomm helper driver that selects SoC/speedbin-specific OPP subsets before instantiating `cpufreq-dt`. It does not implement frequency switching itself; it configures OPP filtering from nvmem/SMEM and optional power-domain attachments.
- Mechanisms: SoC-specific `qcom_cpufreq_match_data` supplies a `get_version()` callback to derive `drv->versions` and sometimes a property name like `"speedX-pvsY-vZ"`. Probe applies `dev_pm_opp_set_config()` per CPU with `supported_hw` and `prop_name`, optionally attaches required PM domains, then registers a `"cpufreq-dt"` platform device.
- Risks/study notes: correctness hinges on efuse/SMEM decoding helpers (`get_krait_bin_format_a/b`, various `*_name_version()` functions). Cleanup is centralized and important because the driver maintains per-CPU OPP config tokens and attached domain lists.
