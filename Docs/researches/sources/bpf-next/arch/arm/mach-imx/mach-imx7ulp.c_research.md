# Research: sources/bpf-next/arch/arm/mach-imx/mach-imx7ulp.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mach-imx7ulp.c`
- Purpose: DT machine descriptor for i.MX7ULP with SIM-based revision decoding, PM init, cpufreq-dt, and cpuidle setup.
- Important symbols: `imx7ulp_set_revision()`, `imx7ulp_init_machine()`, `imx7ulp_init_late()`.
- Dependencies/integration/risk: revision mapping starts at B0 and backfills unknown values to `1.0`; uses syscon regmap rather than ANATOP for revision.
