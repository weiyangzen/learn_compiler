# Research: sources/bpf-next/drivers/devfreq/event/exynos-nocp.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/event/exynos-nocp.c`
- Exynos NoC Probe backend: wraps MMIO/register programming behind `devfreq_event_ops` to expose bandwidth-like counters through one `devfreq_event_dev`.
- Important symbols: `exynos_nocp_set_event()` programs counter sources/alarm modes and enables measurement via regmap; `exynos_nocp_get_event()` reads four counters and combines pairs into 32-bit `load_count`/`total_count`; DT probe maps registers, optionally gets `nocp` clock, and names the event from `np->full_name`.
- Integration/risk notes: only `.set_event` and `.get_event` are implemented, so enable/disable is clock/probe managed rather than per-sample; counter packing assumes specific counter chaining semantics from the hardware registers; errors attempt a partial reset by clearing `STATEN`.
