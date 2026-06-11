# Research: sources/bpf-next/drivers/staging/media/imx/imx-ic.h

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-ic.h`
Small shared header for IMX IC subdevices: `struct imx_ic_priv` carries the IPU device/context plus task-private state, and `struct imx_ic_ops` defines the per-task virtual interface used by `imx-ic-common.c`. Integration role is the contract between the common registrar and task implementations (`prp`, `prpencvf`). Risk is low; study note is that the whole subsystem hinges on these ops tables rather than per-file direct wiring.
