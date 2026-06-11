# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx95-clock.h

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx95-clock.h`
- Purpose: clock ID binding header for i.MX95, exposing source clocks, root clocks, and a few selector/CGC-style IDs to DTS and clock consumers.
- Important symbols/configuration: source IDs are explicitly documented to match SCMI firmware; `IMX95_CCM_NUM_CLK_SRC` is `41` and later root IDs are derived from that base; `IMX95_CLK_RESERVED*` slots preserve numbering; tail entries include selector-like IDs such as `IMX95_CLK_SEL_A55C0`..`A55C5`, `IMX95_CLK_SEL_DRAM`, and `IMX95_CLK_GPU_CGC`.
- Dependencies/integration role: depends on stable numbering shared with i.MX95 SCMI/clock firmware and the Linux clock provider/consumer model; DTS nodes can reference these IDs for clocks exported by NXP clock control.
- Risks/study notes: large flat numeric space is easy to misindex, especially where `+ 123 + n` is used; reserved holes imply ABI preservation rather than cleanup; compare carefully with `imx95-power.h` because clock and power namespaces are related conceptually but not structurally identical.
