# Research: sources/bpf-next/include/uapi/linux/synclink.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/synclink.h`
Purpose: extensive userspace ABI for SyncLink multiprotocol serial adapters. Important symbols: bit masks, HDLC/async mode constants, `MGSL_PARAMS`, counters (`mgsl_icount`), GPIO/event structs, and many `MGSL_IOC*` private ioctls; depends on `<linux/types.h>`. Integration role: line-discipline/configuration/control surface for async, HDLC, and related serial modes. Risks/study: this is legacy hardware ABI with many magic constants, mixed-width fields, and mode-dependent semantics; callers must match exact structure layouts and value ranges.
