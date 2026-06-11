# Research: sources/bpf-next/drivers/s390/char/vmlogrdr.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/vmlogrdr.c`
- Purpose: character driver for z/VM service records (`*LOGREC`, `*ACCOUNT`, `*SYMPTOM`) over IUCV, with optional automatic recording/purge management.
- Important symbols/config: per-service static `sys_ser[]` descriptors, IUCV callbacks updating `connection_established`, `iucv_path_severed`, and `receive_ready`, and sysfs knobs `autopurge`, `purge`, `autorecording`, `recording`.
- Dependencies/integration/risks/study notes: depends on IUCV, CP commands via `cpcmd()`, class/cdev registration, and VM-only execution; reads expose a custom framing scheme with total-length prefix plus `"EOR"` fence, and can splice oversized records across reads using `residual_length`. Risks are single-opener semantics per service, global waitqueues, and a lot of bottom-half/shared-state coordination.
