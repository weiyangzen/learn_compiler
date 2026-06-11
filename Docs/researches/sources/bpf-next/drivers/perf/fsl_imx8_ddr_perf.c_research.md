# Research: sources/bpf-next/drivers/perf/fsl_imx8_ddr_perf.c

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/fsl_imx8_ddr_perf.c`
Implements NXP/Freescale i.MX8 DDR/DB perf monitoring as a platform PMU with up to four counters, one dedicated to cycles. Key configuration is SoC-specific `fsl_ddr_devtype_data` quirks controlling AXI-ID filter capability, enhanced filter semantics, DB-vs-DDR event visibility, and extra format fields (`axi_id`, `axi_mask`, `axi_port`, `axi_channel`). It depends on DT matching, clocks, MMIO, IRQs, perf, and CPU hotplug; integration is direct platform probe with `perf_pmu_register()` and sysfs exposure for events, format, cpumask, filter capabilities, and optional identifier. Hardware handling is unusual: counters are cleared on every read/update, cycle counter overflow IRQ is used to periodically snapshot all events, and some SoCs bias the cycle counter via `CNTL_CP_MASK`. Risks/study notes: filter compatibility is enforced across grouped events; enhanced-filter SoCs change counter units/overflow behavior; `ddr_perf_event_update()` accumulates full raw count after every clear rather than diffing `prev_count`.
