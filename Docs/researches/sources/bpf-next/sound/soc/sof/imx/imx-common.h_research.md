# Research: sources/bpf-next/sound/soc/sof/imx/imx-common.h

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/imx/imx-common.h`
- Purpose: private i.MX SOF definitions for chip descriptors, chip ops, memory descriptors, helper macros, and ops accessors.
- Important content: `IMX_SOF_DEV_DESC` macro for concise `sof_dev_desc` definitions, DAI-entry macros, `imx_ipc_info`, `imx_chip_ops`, `imx_chip_info`, `imx_common_data`.
- Integration role: establishes the descriptor format consumed by `imx-common.c` and the DT-specific drivers.
- Risks/study notes: `get_chip_info(sdev)` macro hard-casts `desc->chip_info`; correctness depends on each DT driver storing an `imx_chip_info` there.
