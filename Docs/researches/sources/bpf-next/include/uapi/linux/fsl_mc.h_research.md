# Research: sources/bpf-next/include/uapi/linux/fsl_mc.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fsl_mc.h`
- Purpose: very small Management Complex command passthrough ABI for NXP MC devices.
- Important symbols: `MC_CMD_NUM_OF_PARAMS`, `struct fsl_mc_command` with little-endian header/params, and `FSL_MC_SEND_MC_COMMAND` ioctl.
- Dependencies/integration/risk: little-endian field types (`__le64`) matter; callers must serialize protocol words correctly regardless of host endianness. This is effectively a raw command mailbox ABI.
