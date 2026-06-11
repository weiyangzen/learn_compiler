# Research: sources/bpf-next/drivers/firmware/arm_scmi/transports/Kconfig

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/transports/Kconfig`
- Purpose: build-time configuration for SCMI transport backends and transport capability marker symbols.
- Important symbols/config: capability booleans `ARM_SCMI_HAVE_TRANSPORT`, `ARM_SCMI_HAVE_SHMEM`, `ARM_SCMI_HAVE_MSG`; transport choices for mailbox, SMC, OP-TEE, VirtIO; atomic-mode toggles for SMC and VirtIO; VirtIO version-1 compliance toggle.
- Dependencies/integration/risk/study notes: these options gate which transport drivers exist and what transport features the core can assume. Study the `select` graph: mailbox/SMC imply shmem, OP-TEE implies both shmem and msg, VirtIO implies msg. Atomic-mode configs change locking/polling behavior in corresponding C files.
