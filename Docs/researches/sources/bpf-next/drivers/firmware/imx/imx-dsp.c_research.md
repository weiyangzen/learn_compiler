# Research: sources/bpf-next/drivers/firmware/imx/imx-dsp.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/imx/imx-dsp.c`
Purpose: host-side DSP IPC transport built on mailbox channels. Important symbols are exported `imx_dsp_ring_doorbell()`, `imx_dsp_request_channel()`, `imx_dsp_free_channel()`, mailbox RX callback `imx_dsp_handle_rx()`, and `imx_dsp_setup_channels()`. Dependencies: mailbox framework plus externally defined `struct imx_dsp_ipc`/ops from `<linux/firmware/imx/dsp.h>`. Integration role: generic transport layer that higher DSP clients attach callbacks to. Risks/study notes: channel naming convention (`txdb*`/`rxdb*`) is hard-coded; remove path manually frees channel-name strings allocated at setup.
