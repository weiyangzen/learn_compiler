# Research: sources/bpf-next/include/uapi/fwctl/bnxt.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/fwctl/bnxt.h`
- Purpose: device-specific FWCTL supplement for Broadcom BNXT.
- Important symbols/configuration: `enum fwctl_bnxt_commands` advertises inline/query/send command classes; `struct fwctl_info_bnxt` exposes `uctx_caps`.
- Dependencies/integration: extends generic `fwctl.h` discovery data for `FWCTL_DEVICE_TYPE_BNXT`; only includes `<linux/types.h>`.
- Risks: this header is intentionally minimal, so capabilities interpretation must come from driver-side documentation or companion code.
- Study notes: treat it as a device-info schema, not a full RPC format definition.
