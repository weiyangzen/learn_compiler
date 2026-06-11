# Research: sources/bpf-next/drivers/media/platform/ti/Kconfig

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/ti/Kconfig`
Top-level TI media platform menu that selects helper modules (`VIDEO_TI_VPDMA`, `VIDEO_TI_SC`, `VIDEO_TI_CSC`) and exposes TI capture/mem2mem drivers including CAL, VIP, VPE, and J721E CSI2RX. It encodes platform gating (`SOC_DRA7XX`, `ARCH_K3`, `COMPILE_TEST`) and pulls in subdirectories via `source`. Study note: this is the configuration entry point for the TI media stack; `VIDEO_TI_CAL_MC` makes CAL media-controller-centric behavior a default policy knob.
