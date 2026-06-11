# Research: sources/bpf-next/drivers/cpufreq/pmac64-cpufreq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/pmac64-cpufreq.c`
- Purpose: cpufreq driver for specific PowerMac G5 variants, with two operating points only (`CPUFREQ_HIGH`/`LOW`). Core state is global: `g5_cpu_freqs`, `g5_pmode_cur`, callback pointers `g5_switch_volt`, `g5_switch_freq`, `g5_query_freq`, and `transition_latency`.
- Mechanisms: supports SMU/SCOM-based switching on Neo2 (`g5_scom_switch_freq`, `g5_smu_switch_volt`, `g5_vdnap_switch_volt`) and platform-function/i2c switching on PowerMac7,2/7,3 (`g5_pfunc_switch_freq`, `g5_pfunc_switch_volt`). It discovers power-mode data and platform functions from OF/device-tree and PMF, then registers a standard `cpufreq_driver`.
- Risks/study notes: frequency and voltage ordering is hand-managed and platform-specific; several loops busy-wait on GPIO/platform-function completion and only warn on timeout. Global mutable state assumes a narrow hardware model and would be fragile under more dynamic CPU/device-tree behavior.
