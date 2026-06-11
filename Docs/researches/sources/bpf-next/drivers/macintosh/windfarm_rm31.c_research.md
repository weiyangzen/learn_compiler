# Research: sources/bpf-next/drivers/macintosh/windfarm_rm31.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_rm31.c`
- Purpose: RackMac3,1 (Xserve G5) thermal controller with per-CPU fan triplets, backside/slots loops, and DIMM-temperature clamping.
- Key symbols: `cpu_fans_tick()`, `backside_fan_tick()`, `slots_fan_tick()`, `dimms_pid`, `dimms_output_clamp`, `cpu_setup_pid()`.
- Dependencies/integration: uses MPU calibration, FCU controls, LM75/LM87/AD7417/MAX6690 sensors, and cpufreq clamp. Control naming matches RackMac fan labels (`cpu-fan-a-*`, etc.).
- Risks: raw pointer capture in notifier callbacks has the same lifetime assumptions as `pm72`. DIMM temperature can raise the minimum CPU fan command indirectly, so CPU and backside loops are coupled. Init log text says “desktop G5,” which looks like a copied message rather than a separate behavior issue.
