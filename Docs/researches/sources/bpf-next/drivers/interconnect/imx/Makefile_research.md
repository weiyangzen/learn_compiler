# Research: sources/bpf-next/drivers/interconnect/imx/Makefile

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/imx/Makefile`
- Purpose: build wiring for i.MX interconnect objects.
- Important symbols/configuration: separate module/object names for common `imx-interconnect` and SoC-specific `imx8mm/mq/mn/mp-interconnect`.
- Dependencies/integration: `CONFIG_INTERCONNECT_IMX` builds only `imx.o`; SoC configs build their own driver objects, which call into the exported common registration helpers in `imx.o`.
- Risks/study notes: common code is not automatically selected by SoC configs at Kconfig level here; correctness relies on config dependency structure.
