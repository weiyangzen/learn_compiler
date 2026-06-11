# Research: sources/bpf-next/drivers/devfreq/tegra30-devfreq.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/tegra30-devfreq.c`
- Tegra ACTMON-based devfreq driver plus custom immutable governor `tegra_actmon`: uses hardware activity monitors and optional CPUFreq influence to derive EMC targets, while exposing the domain as a devfreq cooling device.
- Important symbols: per-device configs define register offsets, watermark thresholds, and CPU-dependency behavior for `MCALL` and `MCCPU`; ISR updates average counts and boost state on watermark interrupts, then `tegra_governor_get_target()` chooses the max target across devices; probe installs an OPP config with `supported_hw`, skips clock programming in generic OPP code, and registers the custom governor devm-managed.
- Integration/risk notes: units are mixed internally in kHz and converted back to Hz for devfreq core; governor start/stop dynamically registers clk and cpufreq notifiers and enables the IRQ, so lifecycle bugs can surface around suspend or interval changes; ACTMON thresholds are derived from current EMC rate, making notifier correctness essential to avoid spurious boosting.
