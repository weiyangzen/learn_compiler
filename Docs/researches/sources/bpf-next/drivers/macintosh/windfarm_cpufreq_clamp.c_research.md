# Research: sources/bpf-next/drivers/macintosh/windfarm_cpufreq_clamp.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_cpufreq_clamp.c`
- Purpose: exposes a boolean Windfarm control `"cpufreq-clamp"` that constrains CPU0’s max frequency through PM QoS/Freq QoS.
- Key symbols: `clamp_set()` toggles between `min_freq` and `max_freq`; `qos_req` is registered with `FREQ_QOS_MAX`; `clamped` is the readable state.
- Dependencies/integration: depends on `cpufreq_cpu_get(0)`, `freq_qos_add_request()`, and the Windfarm control registry. Machine control loops use this control as an emergency throttle path.
- Risks/study notes: policy is taken only from CPU0, so multi-policy systems would not be represented here. `get_cpu_device(0)` is only used as an existence check. Cleanup removes the QoS request only if init completed far enough to create the control.
