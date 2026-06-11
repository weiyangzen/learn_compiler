# Research: sources/bpf-next/drivers/remoteproc/imx_dsp_rproc.c

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/imx_dsp_rproc.c`
- Purpose: i.MX DSP remoteproc driver for HiFi4-class DSPs on i.MX8 variants, with SoC-specific reset/start/stop flows, custom ELF loading, carveout registration, mailbox-based virtqueue signaling, and suspend/resume reload support.
- Important symbols/config: `struct imx_dsp_rproc` owns regmap/reset/mailboxes/clocks/PM state; `struct imx_dsp_rproc_dcfg` wraps generic `imx_rproc_dcfg` plus optional `reset`; address translation tables `imx_dsp_rproc_att_*`; firmware-private resource `struct fw_rsc_imx_dsp` with `FEATURE_SKIP_FW_CONFIRMATION`; module param `no_mailboxes`; platform ops split into MMIO, reset-control, and SCU API modes.
- Dependencies/integration: plugs into `remoteproc` via `imx_dsp_rproc_ops`; uses DT firmware name, reserved-memory regions, optional `mbox-names`, optional `fsl,dsp-ctrl`, reset control `"runstall"`, SCU/SMC services, runtime PM, bulk clocks, and `imx_rproc.h` shared config types.
- Risks/study notes: firmware readiness semantics are dual-mode (`WAIT_FW_CONFIRMATION` can be cleared by resource table or lack of doorbell); custom `memcpy`/`memset` enforce 32-bit IRAM writes and will fail on unaligned destinations; `imx_dsp_rproc_add_carveout()` treats all `ATT_OWN` and non-`vdev0buffer` reserved regions as coredump/carveout memory; system suspend on running DSP may async-reload firmware via `request_firmware_nowait`, so failure paths and state transitions matter.
