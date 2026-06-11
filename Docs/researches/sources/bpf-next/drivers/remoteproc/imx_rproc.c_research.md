# Research: sources/bpf-next/drivers/remoteproc/imx_rproc.c

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/imx_rproc.c`
- Purpose: main i.MX Cortex-M/CM33/CM7 remoteproc driver covering many SoCs and multiple lifecycle control backends: MMIO reset bits, ARM SMC, SCU API, and SCMI System Manager CPU/LMM protocols.
- Important symbols/config: `struct imx_rproc` tracks address maps, mapped memories, mailbox/workqueue, SCU notifier state, resource ownership, and selected platform ops; large `imx_rproc_att_*` tables define device-to-system address translations; `imx_rproc_ops` wires prepare/attach/detach/start/stop/kick/ELF helpers into remoteproc core; config flags `IMX_RPROC_NEED_CLKS` and `IMX_RPROC_NEED_SYSTEM_OFF`.
- Dependencies/integration: depends on DT compatible match data, optional `mbox-names`, reserved memory, SCU ownership/resource IDs (`fsl,resource-id`, `fsl,entry-address`), syscon/gpr phandles, SCMI CPU/LMM services, PM domains, runtime PM, and remoteproc attach/recovery features.
- Risks/study notes: detached-state logic is central and backend-specific; some platforms only support IPC/attach when Linux does not own the remote core; `imx_rproc_addr_init()` silently caps mappings at `IMX_RPROC_MEM_MAX`; mailbox channels are intentionally re-requested in `start()`/`attach()` because `stop()`/`detach()` free them; SCMI LMM path uses Linux-control probing (`IMX_RPROC_FLAGS_SM_LMM_CTRL`) that gates prepare/start/stop permissions.
