# Research: sources/bpf-next/drivers/media/platform/ti/am437x/am437x-vpfe.h

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/ti/am437x/am437x-vpfe.h`
Primary private header for the VPFE driver, defining bus interface types, subdevice/config plumbing, CCDC configuration structures, buffer wrappers, and the top-level `vpfe_device`. It bridges Linux public ABI (`linux/am437x-vpfe.h`, V4L2/VB2 headers) with the driver’s internal capture pipeline. Study note: the driver is architected around one subdevice and one input (`VPFE_MAX_SUBDEV`/`VPFE_MAX_INPUTS` both 1), even though some helper code is written in a more generic style.
