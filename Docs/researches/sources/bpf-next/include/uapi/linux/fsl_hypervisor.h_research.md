# Research: sources/bpf-next/include/uapi/linux/fsl_hypervisor.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fsl_hypervisor.h`
- Purpose: ioctl ABI for Freescale/NXP hypervisor partition management, memory copy, doorbells, and remote DT property access.
- Important symbols: control structs (`fsl_hv_ioctl_restart/status/start/stop/memcpy/doorbell/prop`) and ioctls `FSL_HV_IOCTL_PARTITION_*`, `MEMCPY`, `DOORBELL`, `GETPROP`, `SETPROP`.
- Dependencies/integration/risk: uses `<linux/types.h>` only; all structs include a `ret` field carrying hypervisor error codes in-band. Risk is that semantics like partition `-1` meaning “self” are ABI conventions not encoded by types.
