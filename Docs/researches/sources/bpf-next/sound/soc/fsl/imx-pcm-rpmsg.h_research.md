# Research: sources/bpf-next/sound/soc/fsl/imx-pcm-rpmsg.h

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/imx-pcm-rpmsg.h`
- Purpose: protocol and state header for the i.MX audio RPMsg transport, including on-wire message layout, command IDs, response codes, PCM/RPMsg shared structs, and runtime bookkeeping.
- Important symbols: `TX_*` / `RX_*` command enums, `MSG_TYPE_A/B/C`, packed `struct rpmsg_head`, `param_s`, `param_r`, `rpmsg_msg`, `work_of_rpmsg`, `stream_timer`, and `rpmsg_info`.
- Dependencies/integration: included by both RPMsg transport and machine/platform glue; depends on PM QoS, workqueues, timers, and DMAengine PCM types.
- Risks/study notes: this is protocol ABI. The documentation block and struct layouts must stay consistent with remote firmware. There are visible typos (`IMX_RMPSG_*`, “actully”, “numver”) but the constants themselves are what matter.
