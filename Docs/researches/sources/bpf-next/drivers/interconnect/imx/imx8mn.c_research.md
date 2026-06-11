# Research: sources/bpf-next/drivers/interconnect/imx/imx8mn.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/imx/imx8mn.c`
- Purpose: static topology and driver for i.MX8MN.
- Important symbols/configuration: same pattern as i.MX8MM but with `bw_div = 4` adjustments and a topology tailored to MN blocks such as GPU, CSI1/2, ISI, USB, audio, and ENET.
- Dependencies/integration: uses `<dt-bindings/interconnect/imx8mn.h>` plus shared `imx_icc_register`.
- Risks/study notes: again a simplified topology; any mismatch between DT binding IDs and the `nodes[]` array directly affects onecell translation.
