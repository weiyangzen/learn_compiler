# Research: sources/bpf-next/include/uapi/linux/stm.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/stm.h`
Purpose: userspace interface for System Trace Module devices. Important symbols: `struct stp_policy_id` with flexible `id[]`, limits `STP_MASTER_MAX`/`STP_CHANNEL_MAX`, and ioctls `STP_POLICY_ID_SET/GET` and `STP_SET_OPTIONS`; depends on `<linux/types.h>`. Integration role: allocates/query trace master/channel assignments and device options. Risks/study: caller-computed `size` is part of the ABI contract, flexible payload sizing must be exact, and reserved fields signal future extensibility.
